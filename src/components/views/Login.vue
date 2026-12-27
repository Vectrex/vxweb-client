<script setup>
  import { useAuthStore } from '@/stores/auth'
  import { HomeIcon } from '@heroicons/vue/20/solid'
  import Logo from '@/components/misc/logo.vue'
  import FormTitle from '@/components/views/shared/FormTitle.vue'
  import FormElementGroup from '@/components/views/shared/FormElementGroup.vue'
  import { vxFetch } from '@/composables/useVxFetch'
  import { fetchJson } from '@/util/fetchJson'
  import VerificationCodeInput from '@/components/app/VerificationCodeInput.vue'
  import { Confirm, Modal, PasswordInput, SubmitButton, VFocus, VFloatingLabel, VxVueTransition } from 'vx-vue'
  import { ref } from 'vue'
  import router from '@/router'

  const emit = defineEmits(['notify', 'fetch-error'])
  const authStore = useAuthStore()
  const form = ref({})
  const code = ref('')
  const email = ref('')
  const busy = ref(false)
  const twoFactorDialog = ref(null)
  const codeInput = ref(null)
  const showPasswordForgotten = ref(false)
  const disablePasswordReset = JSON.parse((import.meta.env.VITE_DISABLE_PASSWORD_RESET || 'true').toLowerCase())

  const fields = [
    { model: 'username', attrs: { placeholder: 'Username', class: 'w-full' } },
    { model: 'password', type: PasswordInput, attrs: { placeholder: 'Passwort', class: 'w-full' } },
  ]
  const submit = async () => {
    if (form.value.username && form.value.password) {
      busy.value = true
      try {
        const response = await fetchJson(vxFetch('login').post(form.value))

        // 2FA won't provide the bearer token prior to solving the challenge

        if (response?.user?.twoFactorEnabled) {
          twoFactorDialog.value.open('Anmeldung mit OTP abschließen').
          then(async() => {
            const tokenResponse = await fetchJson(vxFetch('2fa/verify').post({ code: code.value, username: response.user.username }))
            if (tokenResponse.bearerToken) {
              authStore.authenticate( { ...response, bearerToken: tokenResponse.bearerToken })
              await router.push({ name: 'articles' })
            } else {
              emit('notify', tokenResponse)
              code.value = ''
            }
          }).catch(() => {})
        } else if(response?.bearerToken) {
          authStore.authenticate(response)
          await router.push({ name: 'articles' })
        } else {
          emit('notify', response)
        }
      } catch (error) {
        emit('fetch-error', error)
      } finally {
        busy.value = false
      }
    }
  }
  const showDialog = () => {
    showPasswordForgotten.value = true
    email.value = ''
  }
  const hideDialog = () => {
    showPasswordForgotten.value = false
  }
  const requestPassword = async () => {
    if(/[^@]+@[^@]/.test(email.value)) {
      busy.value = true
      try {
        const response = await fetchJson(vxFetch('request-password').put({ email: email.value, href: location.href }))
        if (!response?.success) {
          emit('notify', response)
        }
        else {
          emit('notify', { ...response, timeout: 0 })
        }
      } catch (error) {
        emit('fetch-error', error)
      } finally {
        busy.value = false
        hideDialog()
      }
    }
  }
  const getWindow = () => window
</script>

<template>
  <div class="flex flex-col justify-center py-12 min-h-screen sm:px-6 lg:px-8 bg-slate-200">
    <vx-vue-transition name="appear" appear>
      <div class="mt-8 ring-1 shadow-sm sm:mx-auto sm:w-full sm:max-w-xl ring-black/5" @keydown.enter="submit">
        <div class="flex items-baseline px-10 pt-16 pb-0 space-x-2 text-white rounded-t bg-vxvue">
          <logo class="w-1/2" />
          <span class="text-2xl">Administration</span>
        </div>

        <div class="py-8 px-4 space-y-4 bg-white sm:px-10">
          <form-element-group v-model="form" :fields="fields" class="space-y-2" />
          <div class="flex justify-between items-center">
            <submit-button :busy="busy" theme="success" class="button" @submit="submit">
              Anmelden
            </submit-button>
            <button v-if="!disablePasswordReset" class="text-rose-600 hover:text-rose-500 link" @click="showDialog">
              Passwort vergessen?
            </button>
            <span v-if="!getWindow().location.host.match(/^localhost/)" class="flex space-x-1">
              <home-icon class="size-5" />
              <a :href="getWindow().location.protocol + '//' + getWindow().location.host" class="text-rose-600 hover:text-rose-500 link">
                {{ getWindow().location.host }}
              </a>
            </span>
          </div>
        </div>
      </div>
    </vx-vue-transition>
    <modal :show="showPasswordForgotten" container-class="w-full lg:w-1/2 xl:w-1/4" @clicked-outside="hideDialog">
      <template #title>
        <form-title class="w-full text-white bg-vxvue-500" @cancel="hideDialog">
          Passwort vergessen?
        </form-title>
      </template>
      <template #default>
        <div class="py-8 px-4 space-y-4 sm:px-10">
          <input
            v-model.trim="email"
            v-focus
            v-floating-label
            type="text"
            class="w-full form-input"
            placeholder="E-Mail"
            @keydown.enter="requestPassword"
            @keydown.esc="hideDialog"
          >
          <div class="flex justify-center">
            <submit-button :busy="busy" theme="success" class="button" @submit="requestPassword">
              Passwort anfordern
            </submit-button>
          </div>
        </div>
      </template>
    </modal>

    <confirm
      ref="twoFactorDialog"
      :buttons="[{ class: 'success', label: 'Weiter' }]"
      :autofocus="false"
      header-class="text-white bg-success"
    >
      <div class="flex flex-col items-center space-y-4">
        <verification-code-input ref="codeInput" v-model="code" @complete="codeInput.$el.closest('.confirm-panel')?.querySelector('button').focus()" />
      </div>
    </confirm>
  </div>
</template>