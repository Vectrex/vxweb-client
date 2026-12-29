<script setup>
import { ref, watch, nextTick, onMounted, useTemplateRef } from 'vue'

  const modelValue = defineModel('modelValue', { type: String, default: '' })
  const props = defineProps({
    length: { type: Number, default: 6 },
    disabled: Boolean
  })

  const emit = defineEmits(['complete'])
  const $el = useTemplateRef('rootEl')
  defineExpose({ $el })
  const inputs = ref([])
  const digits = ref(Array(props.length).fill(''))

  const focusInput = ndx => {
    if (ndx < inputs.value.length) inputs.value[ndx].focus()
  }
  const updateModel = () => {
    const code = digits.value.join('')
    modelValue.value = code
    if (code.length === props.length && !code.includes(' ')) emit('complete', code)
  }
  const handleInput = async (ndx, e) => {
    const v = e.target.value.replace(/\D/g, '')
    digits.value[ndx] = v

    if (v && ndx < props.length - 1) {
      await nextTick()
      focusInput(++ndx)
    }
    updateModel()
  }
  const handleDel = async ndx => {
    if (!digits.value[ndx] && ndx) {
      await nextTick()
      focusInput(--ndx)
    }
  }
  const handlePaste = e => {
    const pasted = e.clipboardData.getData('text').replace(/\D/g, '')
    if (!pasted) return

    e.preventDefault()
    const chars = pasted.slice(0, props.length).split('')
    digits.value = [...chars, ...Array(props.length - chars.length).fill('')]
  
    nextTick(() => focusInput(Math.min(chars.length, props.length - 1)))
    updateModel()
  }

  watch(modelValue, v => {
        if (!v) {
          digits.value = Array(props.length).fill('')
          return
        }

        const chars = v.replace(/\D/g, '').slice(0, props.length).split('')
        digits.value = [...chars, ...Array(props.length - chars.length).fill('')]
      },
      { immediate: true }
  )

  onMounted(async () => {
    await nextTick()
    focusInput(0)
  })
</script>

<template>
  <div ref="rootEl" class="flex gap-2">
    <input
      v-for="(_, ndx) in length"
      :key="ndx"
      ref="inputs"
      v-model="digits[ndx]"
      type="text"
      inputmode="numeric"
      maxlength="1"
      class="form-input rounded-md w-10 text-center"
      :disabled="disabled"
      @input="handleInput(ndx, $event)"
      @keydown.delete="handleDel(ndx, $event)"
      @paste="handlePaste"
    >
  </div>
</template>
