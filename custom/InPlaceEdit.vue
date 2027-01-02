<template>
  <div class="relative group flex items-center" @click.stop>
    <!-- Normal value display -->
    <div v-if="!isEditing" class="flex items-center">
      <ValueRenderer :column="column" :record="record" />
      <Button
        v-if="!column.editReadonly && resource.options?.allowedActions?.edit === true && (column.showIn?.edit !== false || meta.hiddenByFlag || column.allowModifyWhenNotShowInEdit)"
        @click="startEdit"
        variant="ghost"
        size="sm"
        iconOnly
        class="ml-1 opacity-0 group-hover:opacity-100 focus-visible:opacity-100 transition"
      >
        <IconPencil />
      </Button>
    </div>

    <!-- Edit mode -->
    <div v-else class="flex items-center gap-2 min-w-[200px] w-full">
      <ColumnValueInputWrapper
        ref="input"
        class="flex-grow w-full"
        :source="'edit'"
        :column="column"
        :currentValues="currentValues"
        :mode="mode"
        :columnOptions="columnOptions"
        :unmasked="unmasked"
        :resource="resource"
        :setCurrentValue="setCurrentValue"
        @update:unmasked="unmasked[$event] = !unmasked[$event]"
      />
      <div class="flex gap-1">
        <Button
          @click="saveEdit"
          :disabled="!isChanged || saving"
          :loader="saving"
          iconOnly
        >
          <IconCheck />
        </Button>
        <Button
          @click="cancelEdit"
          :disabled="saving"
          variant="secondary"
          iconOnly
        >
          <IconX />
        </Button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, provide, reactive } from 'vue';
import { IconPencil, IconCheck, IconX } from '@iconify-prerendered/vue-lucide';
import { Button } from '@/afcl';
import { callAdminForthApi, createSearchInputHandlers, loadMoreForeignOptions, searchForeignOptions } from '@/utils';
import { showErrorTost, showSuccesTost } from '@/composables/useFrontendApi';
import ValueRenderer from '@/components/ValueRenderer.vue';
import ColumnValueInputWrapper from '@/components/ColumnValueInputWrapper.vue';
import { useI18n } from 'vue-i18n';

const { t } = useI18n();
const props = defineProps(['column', 'record', 'resource', 'adminUser', 'meta']);
const isEditing = ref(false);
const editValue = ref(null);
const saving = ref(false);
const input = ref(null);
const columnOptions = ref({});
const mode = ref('edit');
const currentValues = ref({});
const unmasked = ref({});
const isChanged = computed(() => {
  const original = toKeys(props.record[props.column.name]);
  const current = currentValues.value[props.column.name];

  return JSON.stringify(toEditorText(original)) !== JSON.stringify(current);
});

// cells hold a foreign key as { pk, label }, the input and the server work with the key
const foreignLabels = {};

function toKeys(value, column = props.column) {
  if (!column.foreignResource) {
    return value;
  }
  return Array.isArray(value) ? value.map((v) => v?.pk ?? v) : value?.pk ?? value;
}

function toCellValue(value) {
  if (!props.column.foreignResource || value === null || value === undefined) {
    return value;
  }
  return Array.isArray(value) ? value.map(toCellValue) : { pk: value, label: foreignLabels[value] ?? value };
}

const optionsState = {
  columns: [props.column],
  resourceId: props.resource.resourceId,
  columnOptions,
  columnLoadingState: reactive({ [props.column.name]: { loading: false, hasMore: true } }),
  columnOffsets: { [props.column.name]: 0 },
  columnEmptyResultsCount: { [props.column.name]: 0 },
};
const loadMoreOptions = (columnName, searchTerm = '') => loadMoreForeignOptions({ ...optionsState, columnName, searchTerm });

provide('columnLoadingState', optionsState.columnLoadingState);
provide('loadMoreOptions', loadMoreOptions);
provide('onSearchInput', createSearchInputHandlers(
  optionsState.columns,
  (columnName, searchTerm) => searchForeignOptions({ ...optionsState, columnName, searchTerm }),
));

async function loadOptions() {
  const { name } = props.column;
  // a search in an earlier edit left only its results, so start from the first page again
  columnOptions.value[name] = [];
  optionsState.columnOffsets[name] = 0;
  Object.assign(optionsState.columnLoadingState[name], { loading: false, hasMore: true, searchTerm: '' });
  await loadMoreOptions(name);
  const options = columnOptions.value[name];
  // the current records can be outside of the first page
  for (const current of [props.record[name]].flat()) {
    if (current?.pk === undefined) {
      continue;
    }
    foreignLabels[current.pk] = current.label;
    if (!options.some((o) => o.value === current.pk)) {
      options.unshift({ value: current.pk, label: String(current.label) });
    }
  }
}

function startEdit() {
  const value = toKeys(props.record[props.column.name]);
  // the whole record, as on the edit page, for components which look at other fields
  const record = { ...props.record };
  for (const column of props.resource.columns.filter((c) => c.foreignResource)) {
    record[column.name] = toKeys(record[column.name], column);
  }
  currentValues.value = {
    ...record,
    [props.column.name]: props.column.isArray?.enabled 
      ? (Array.isArray(value) ? value : [value]).filter(v => v !== null && v !== undefined)
      : toEditorText(value)
  };
  isEditing.value = true;
  if (props.column.foreignResource) {
    loadOptions();
  }
}

// an own edit component gets the value as it is
const isJson = props.column.type === 'json' && !props.column.isArray?.enabled && !props.column.components?.edit;

// JSON is edited as text, the server parses it on save
function toEditorText(value) {
  return isJson && value !== null && value !== undefined ? JSON.stringify(value, null, 2) : value;
}

function cancelEdit() {
  isEditing.value = false;
  editValue.value = null;
}

function setCurrentValue(field, value, arrayIndex = undefined) {
  const picked = props.column.foreignResource && columnOptions.value[field]?.find((o) => o.value === value);
  if (picked) {
    foreignLabels[value] = picked.label;
  }
  if (arrayIndex !== undefined && props.column.isArray?.enabled) {
    // Handle array updates
    if (!Array.isArray(currentValues.value[field])) {
      currentValues.value[field] = [];
    }
    
    const newArray = [...currentValues.value[field]];
    
    if (arrayIndex >= newArray.length) {
      // When adding a new item, always add null
      newArray.push(null);
    } else {
      // For existing items, handle type conversion
      if (props.column.isArray?.itemType && ['integer', 'float', 'decimal'].includes(props.column.isArray.itemType)) {
        // a JS number would round an id past 2^53, so such an id stays as it came
        newArray[arrayIndex] = value === null || value === '' ? null : Math.abs(+value) > Number.MAX_SAFE_INTEGER ? value : +value;
      } else {
        newArray[arrayIndex] = value;
      }
    }
    
    // Assign the new array
    currentValues.value[field] = newArray;
    editValue.value = newArray;
  } else {
    // Handle non-array updates
    currentValues.value[field] = value;
    editValue.value = value;
  }
}

async function saveEdit() {
  saving.value = true;
  try {
    const result = await callAdminForthApi({
      method: 'POST',
      path: `/plugin/${props.meta.pluginInstanceId}/update-field`,
      body: {
        resourceId: props.resource.resourceId,
        recordId: props.record._primaryKeyValue,
        field: props.column.name,
        value: currentValues.value[props.column.name]
      }
    });

    if (!result) return;

    if (result.error) {
      showErrorTost(result.error);
      return;
    }

    showSuccesTost(t('Field updated successfully'));
    props.record[props.column.name] = toCellValue(result.value === undefined ? currentValues.value[props.column.name] : result.value);
    isEditing.value = false;
  } finally {
    saving.value = false;
  }
}
</script>
