<script setup>
  import { Editor, EditorContent } from '@tiptap/vue-3'
  import Document from '@tiptap/extension-document'
  import Text from '@tiptap/extension-text'
  import Bold from '@tiptap/extension-bold'
  import Italic from '@tiptap/extension-italic'
  import ListItem from '@tiptap/extension-list-item'
  import BulletList from '@tiptap/extension-bullet-list'
  import OrderedList from '@tiptap/extension-ordered-list'
  import Paragraph from '@tiptap/extension-paragraph'
  import HardBreak from '@tiptap/extension-hard-break'
  import History from '@tiptap/extension-history'
  import Link from '@tiptap/extension-link'
  import Image from '@tiptap/extension-image'
  import Heading from '@tiptap/extension-heading'
  import { Extension, Node } from '@tiptap/core'
  import {
    ArrowUturnLeftIcon,
    ArrowUturnRightIcon,
    CodeBracketSquareIcon,
    LinkIcon,
    PhotoIcon,
    TrashIcon,
    CheckIcon
  } from '@heroicons/vue/24/solid'
  import { Modal } from 'vx-vue'
  import tiptapFiles from '@/components/misc/tiptap-files.vue'
  import FormTitle from '@/components/views/shared/FormTitle.vue'
  import { onBeforeUnmount, ref, watch } from 'vue'

  const model = defineModel({ type: String, default: '' })
  const props = defineProps({ fileManagerDisable: Boolean })
  const emit = defineEmits(['openFileManager'])
  const showSrc = ref(false)
  const showModal = ref(false)
  const onlyImages = ref(false)
  const linkData = ref({})
  const Classes = Extension.create({
    addGlobalAttributes() {
      return [{
        types: [
          'paragraph', 'heading', 'hardBreak', 'bulletList', 'orderedList',
          'listItem', 'bold', 'italic', 'image'
        ],
        attributes: { class: { default: null } }
      }]
    }
  })
  const Svg = Node.create({
    name: 'svg',
    group: 'inline',
    inline: true,
    atom: true,
    addAttributes() {
      return {
        markup: {
          default: null,
          rendered: false,
          parseHTML: element => element.outerHTML
        }
      }
    },
    parseHTML() {
      return [{ tag: 'svg' }]
    },
    renderHTML({ node }) {
      const template = document.createElement('template')
      template.innerHTML = node.attrs.markup || '<svg></svg>'
      return template.content.firstElementChild
    }
  })
  const editor = new Editor({
    extensions: [
      Classes,
      Svg,
      Document,
      Text,
      Paragraph,
      Heading.configure({ levels: [1, 2, 3, 4] }),
      HardBreak,
      History,
      BulletList,
      OrderedList,
      ListItem,
      Bold,
      Italic,
      Link.configure({
        openOnClick: false,
        HTMLAttributes: {
          rel: 'noopener noreferrer',
          target: null
        }
      }),
      Image.configure({
        HTMLAttributes: {
          class: 'object-cover'
        }
      })
    ],
    content: model.value,
    onUpdate: () => model.value = editor.getHTML()
  })
  const buttonClass = (isActive = null, params = {}) => 'icon-link' + (isActive && editor.isActive(isActive, params) ? ' bg-slate-400' : '')
  const toggleStyle = (style, params = {}) => editor.chain().focus()['toggle' + (style && String(style[0]).toUpperCase() + String(style).slice(1))](params).run()
  const pickLink = () => {
    onlyImages.value = false
    showModal.value = true
    linkData.value.href = editor.getAttributes('link').href
    linkData.value.target = editor.getAttributes('link').target === '_blank'
  }
  const pickImage = () => {
    onlyImages.value = true
    showModal.value = true
  }
  const handlePick = fileObj => {
    if (onlyImages.value) {
      editor.commands.setImage({ src: fileObj.url })
      showModal.value = false
    }
    else {
      linkData.value.href = fileObj.url
    }
  }
  const confirmLink = () => {
    if(!linkData.value.href) {
      editor.chain().focus().unsetLink().run()
    }
    else {
      editor.chain().focus().extendMarkRange('link').setLink({ href: linkData.value.href, target: linkData.value.target ? '_blank' : null }).run()
    }
    showModal.value = false
  }

  watch (model, v => { if(editor.getHTML() !== v) { editor.commands.setContent(v, { emitUpdate: false }) }})
  onBeforeUnmount(() => editor.destroy())
</script>

<template>
  <div>
    <div class="flex items-center justify-start rounded-t bg-slate-200 p-1">
      <div class="flex space-x-1 border-r border-slate-500 px-1">
        <button :class="buttonClass()" @click="editor.commands.undo()">
          <arrow-uturn-left-icon class="size-5" />
        </button>
        <button :class="buttonClass()" @click="editor.commands.redo()">
          <arrow-uturn-right-icon class="size-5" />
        </button>
      </div>
      <div class="flex space-x-1 border-r border-slate-500 px-1">
        <button :class="buttonClass('bold')" @click="toggleStyle('bold')">
          <strong class="block h-5">Ab</strong>
        </button>
        <button :class="buttonClass('italic')" @click="toggleStyle('italic')">
          <em class="block h-5">Ab</em>
        </button>
        <button :class="buttonClass('bulletList')" @click="toggleStyle('bulletList')">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="size-5"><path fill="none" d="M0 0h24v24H0z" /><path d="M8 4h13v2H8V4zM4.5 6.5a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zm0 7a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zm0 6.9a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3zM8 11h13v2H8v-2zm0 7h13v2H8v-2z" fill="currentColor" /></svg>
        </button>
        <button :class="buttonClass('orderedList')" @click="toggleStyle('orderedList')">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="size-5"><path fill="none" d="M0 0h24v24H0z" /><path d="M8 4h13v2H8V4zM5 3v3h1v1H3V6h1V4H3V3h2zM3 14v-2.5h2V11H3v-1h3v2.5H4v.5h2v1H3zm2 5.5H3v-1h2V18H3v-1h3v4H3v-1h2v-.5zM8 11h13v2H8v-2zm0 7h13v2H8v-2z" fill="currentColor" /></svg>
        </button>
        <select class="form-select">
          <option
            value=""
            :disabled="true"
            :selected="!editor.isActive('heading')"
          >
            Überschrift
          </option>
          <option
            v-for="i in [1, 2, 3, 4]"
            :key="'heading-' + i"
            :value="i"
            :selected="editor.isActive('heading', { level: i })"
            @click="toggleStyle('heading', { level: i })"
          >
            H{{ i }}
          </option>
        </select>
      </div>
      <div class="flex space-x-1 border-r border-slate-500 px-1">
        <button :class="buttonClass('link')" @click="pickLink">
          <link-icon class="size-5" />
        </button>
        <button v-if="!fileManagerDisable" :class="buttonClass('image')" @click="pickImage">
          <photo-icon class="size-5" />
        </button>
      </div>
      <div class="flex space-x-1 px-1">
        <button :class="['icon-link', showSrc ? 'bg-slate-400' : '']" @click="showSrc = !showSrc">
          <code-bracket-square-icon class="size-5" />
        </button>
      </div>
    </div>
    <editor-content :editor="editor" class="prose w-full max-w-none px-2" />
    <textarea v-if="showSrc" class="my-2 min-h-32 w-full form-textarea text-sm" :value="model" @blur="model = $event.target.value" />

    <modal :show="showModal" container-class="w-full lg:w-3/4 max-h-[90vh]">
      <template #title>
        <form-title @cancel="showModal = false">
          {{ onlyImages ? 'Bilddatei selektieren...' : 'Zieladresse eingeben oder Datei wählen...' }}
        </form-title>
      </template>
      <template #default>
        <div class="space-y-4 py-4">
          <div v-if="!onlyImages" class="flex items-center space-x-2 px-4">
            <div class="relative grow">
              <input id="link-input" v-model.trim="linkData.href" class="peer form-input w-full" placeholder=" ">
              <label for="link-input" class="floating-label">Vollständige Zieladresse (https://...)</label>
            </div>
            <button class="icon-link" @click="linkData.href = ''">
              <trash-icon class="size-5" />
            </button>
            <input id="set-target" v-model="linkData.target" type="checkbox" class="form-checkbox"><label for="set-target">in eigenem Tab öffnen</label>
            <button class="icon-link" @click="confirmLink">
              <check-icon class="size-5" />
            </button>
          </div>
          <div class="px-4">
            <tiptap-files :only-images="onlyImages" @pick-file="handlePick" />
          </div>
        </div>
      </template>
    </modal>
  </div>
</template>