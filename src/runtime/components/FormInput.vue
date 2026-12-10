<script lang="ts" setup>
import { computed, inject, ref, type FunctionDirective } from 'vue'
import { vMaska, type MaskInputOptions } from "maska"
import { useRuntimeConfig } from '#app'
import { Form } from '#imports'

const props = defineProps<{ 
  name: string, 
  label?: string, 
  rules?: Array<string | {[key: string]: string[]}>, 
  type?: string, 
  mask?: string,
  suggestions?: {
    type?: 'list' | 'api' | 'custom',
    fetchUrl?: string,
    responsePath?: string,
    responseKey?: string,
    values?: string[] | { [key: string]: string } | string
  },
  tokens?: {[key: string]: string},
  required?: boolean, 
  checked?: boolean, 
  disabled?: boolean,
  readonly?: boolean,
  min?: number,
  max?: number,
  value?: string, 
  placeholder?: string 
}>()

const form = inject('form') as Form
const formInput = ref()
const type = computed(() => props.type ?? 'text')

const maskOptions: MaskInputOptions = {
  tokens: {
    'A': { pattern: /[A-Z -]/, transform: (str: string) => str.toLocaleUpperCase(), multiple: true },
  }
}
const isMaskEnabled = useRuntimeConfig().public.form.mask

// The mask is bound to this input as soon as it is mounted. It used to be set a
// second later on every [data-maska] input of the page: an input typed into or
// autofilled meanwhile kept its unmasked value in the form state, and failed
// validation while showing a masked value.
// maska's directive is a function directive (bound on mount, re-masked on update)
// that reads its options from the directive argument, typed as a string by Vue.
// Once masked, the input stays handed to maska: when its mask is removed,
// maska replaces the instance with one that leaves the value as typed.
const applyMask = vMaska as FunctionDirective<HTMLElement>
let isMasked = false
const vMask: FunctionDirective<HTMLInputElement> = (el, binding, vnode, prevVNode) => {
  if (isMaskEnabled && (el.dataset.maska || isMasked)) {
    isMasked = true
    applyMask(el, { ...binding, arg: maskOptions as unknown as string }, vnode, prevVNode)
  }
}
</script>

<template>
  <FormInputContainer v-bind="props">
    <input 
      :id="name"
      ref="formInput"
      v-model="form.data.state[name]"
      v-mask
      :data-maska="mask"
      :type="type" 
      v-bind:required="required || undefined" 
      v-bind:disabled="disabled || undefined"
      v-bind:readonly="readonly || undefined"
      :placeholder="placeholder" 
      :min="min"
      :max="max"
      :checked="checked"
      :list="suggestions ? `${name}-list` : undefined"
    >
    <FormSuggest 
      v-if="suggestions"
      :name="name"
      v-bind="suggestions"
    />
  </FormInputContainer>
</template>
