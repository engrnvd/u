<script lang="ts" setup>
import { computed, ref } from 'vue'
import { inputEmits, inputProps } from '../helpers/input-helper'
import CheckBoldIcon from '../icons/CheckBold.vue'
import CloseIcon from '../icons/Close.vue'
import MenuDownIcon from '../icons/MenuDown.vue'
import UChip from './UChip.vue'
import UDropdown from './UDropdown.vue'
import UFormElement from './UFormElement.vue'
import UInput from './UInput.vue'
import UMenuItem from './UMenuItem.vue'

const props = defineProps({
    ...inputProps,
    options: { type: Array, default: () => [] },
    valueField: { type: String, required: false },
    labelField: { type: String, required: false },
    labelFn: { type: Function, required: false },
    // modelValue is an array; the chosen options are shown as chips inside the field
    multiple: { type: Boolean, default: false },
})

const query = ref('')
let uSelectEl = ref()
const filteredItems = computed(() => props.options.filter(o => getLabel(o).toLowerCase().includes(query.value.toLowerCase())))
const selectedOption = computed(() => props.options.find(o => o === props.modelValue || o[props.valueField] === props.modelValue))

const selectedValues = computed(() => props.multiple && Array.isArray(props.modelValue) ? props.modelValue : [])
const selectedOptions = computed(() => props.options.filter(o => selectedValues.value.includes(getValue(o))))

let caretColor = computed(() => {
    if (props.errors.length) return 'text-danger'
    if (uSelectEl.value?.open) return 'text-primary'
    return 'text-muted'
})

function getValue(option) {
    return props.valueField ? option[props.valueField] : option
}

function isSelected(option) {
    return props.multiple ? selectedOptions.value.includes(option) : selectedOption.value === option
}

function toggle(option) {
    const value = getValue(option)
    emit('update:modelValue', isSelected(option)
        ? selectedValues.value.filter(v => v !== value)
        : [...selectedValues.value, value])
}

function removeLast() {
    if (!query.value && selectedOptions.value.length) toggle(selectedOptions.value.at(-1))
}

function getLabel(option) {
    if (props.labelFn) return props.labelFn(option)
    if (props.labelField) return option[props.labelField]
    return option
}

function select(option) {
    query.value = ''
    if (props.multiple) toggle(option)
    else emit('update:modelValue', getValue(option))
}

async function clear() {
    emit('update:modelValue', '')
    setTimeout(() => {
        uSelectEl.value.ddEl.querySelector('input').focus()
    }, 50)
}

function selectedOptionEdited(e) {
    if (e.key === 'Backspace') clear()
}

const emit = defineEmits([...inputEmits])
</script>

<template>
    <UDropdown ref="uSelectEl" :auto-close="!multiple">
        <UFormElement :errors="uSelectEl?.open ? [] : errors">
            <div class="relative">
                <div
                    v-if="multiple"
                    :class="{'!border-danger': errors.length}"
                    class="u-field-styles flex !h-auto min-h-[var(--field-height)] w-full flex-wrap items-center gap-1 py-1 !pr-9"
                >
                    <UChip v-for="option in selectedOptions" :key="getValue(option)" class="!cursor-default gap-1 !px-3 !py-0.5">
                        {{ getLabel(option) }}
                        <button
                            :aria-label="`Remove ${getLabel(option)}`"
                            class="relative z-10 text-muted hover:text-danger"
                            type="button"
                            @click.stop="toggle(option)"
                        >
                            <CloseIcon/>
                        </button>
                    </UChip>
                    <input
                        v-model="query"
                        :aria-label="label"
                        :class="query ? 'min-w-24' : 'min-w-4'"
                        class="w-0 flex-1 border-0 bg-transparent !p-0 outline-none"
                        @keydown.backspace="removeLast"
                    >
                </div>
                <UInput
                    v-else-if="modelValue && !query"
                    :class="{'!border-danger': errors.length}"
                    :label="label"
                    :model-value="getLabel(selectedOption)"
                    class="w-full"
                    @keydown="selectedOptionEdited"
                />
                <UInput
                    v-else
                    v-model="query"
                    :class="{'!border-danger': errors.length}"
                    :label="label"
                    class="w-full"
                />

                <div :class="caretColor" class="all-center absolute right-0 top-0 h-full px-2 text-xl">
                    <MenuDownIcon/>
                </div>
            </div>
        </UFormElement>

        <template #content>
            <TransitionGroup class="py-2 w-full relative overflow-hidden" name="list" tag="div">
                <div v-for="option in filteredItems" :key="option as PropertyKey" class="overflow-hidden">
                    <UMenuItem @click="select(option)">
                        <div class="flex-grow">{{ getLabel(option) }}</div>
                        <CheckBoldIcon v-if="isSelected(option)" class="text-primary"/>
                    </UMenuItem>
                </div>
            </TransitionGroup>
        </template>
    </UDropdown>
</template>
