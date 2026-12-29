<script setup>
  import { useAuthStore } from '@/stores/auth'
  import VerificationCodeInput from '@/components/app/VerificationCodeInput.vue'
  import Divider from '@/components/misc/divider.vue'
  import FormElementGroup from '@/components/views/shared/FormElementGroup.vue'
  import { vxFetch } from '@/composables/useVxFetch'
  import { fetchJson } from '@/util/fetchJson'
  import { QrCode } from '@vectrex/vue-qr-code'
  import { Confirm, PasswordInput, SubmitButton } from 'vx-vue'
  import { onMounted, ref } from 'vue'

  const emit = defineEmits(['notify', 'fetch-error', 'cancel'])

  const fields = [
    { model: 'username', default: '', required: true, attrs: { placeholder: 'Username', maxlength: 128, autocomplete: "off", class: "w-full form-input" }},
    { model: 'email', default: '', required: true, attrs: { placeholder: 'E-Mail', maxlength: 128, autocomplete: "off", class: "w-full form-input" }},
    { model: 'name', default: '', required: true, attrs: { placeholder: 'Name', maxlength: 128, autocomplete: "off", class: "w-full form-input" }},
    { model: 'new_PWD', type: PasswordInput, default: '', attrs: { placeholder: 'Neues Passwort', maxlength: 128, autocomplete: "off", class: "w-full" }},
    { model: 'new_PWD_verify', type: PasswordInput, default: '', attrs: { placeholder: 'Passwort wiederholen', maxlength: 128, autocomplete: "off", class: "w-full" }}
  ]
  const authStore = useAuthStore()
  const form = ref({})
  const errors = ref({})
  const busy = ref(false)
  const notifications = ref([])
  const otpUrl = ref('')
  const code = ref('')
  const twoFactorDialog = ref(null)
  const confirmDialog = ref(null)
  const codeInput = ref(null)

  const submit = async () => {
    busy.value = true
    try {
      const response = await fetchJson(vxFetch('profile').post(form.value)) || {}
      if (response.success) authStore.credentials.user = response.payload
      errors.value = response.errors || {}
      emit('notify', response)
    } catch (error) {
      emit('fetch-error', error)
    } finally {
      busy.value = false
    }
  }
  const disable2FA = () => {
    busy.value = true
    try {
      confirmDialog.value.open('2-Faktor Authentifizierung deaktivieren').then(async () => {
        const response = await fetchJson(vxFetch('2fa/disable').post())
        form.value.twoFactorEnabled = response.success && response.twoFactorEnabled
        emit('notify', response)
      }).
      catch(() => {})
    } catch (error) {
      emit('fetch-error', error)
    } finally {
      busy.value = false
    }
  }
  const enable2FA = async () => {
    busy.value = true
    try {
      const response = await fetchJson(vxFetch('2fa/setup').post(form.value))
      otpUrl.value = response.uri
      twoFactorDialog.value.open('2-Faktor Authentifizierung einrichten').
      then(async () => {
        const response = await fetchJson(vxFetch('2fa/enable').post({ code: code.value }))
        form.value.twoFactorEnabled = response.success && response.twoFactorEnabled
        emit('notify', response)
      }).
      catch(() => {})
    } catch (error) {
      emit('fetch-error', error)
    } finally {
      busy.value = false
    }
  }

  onMounted(async () => {
    try {
      const response = await fetchJson(vxFetch('profile')) || {}
      notifications.value = response.notifications || []
      form.value = response.formData || Object.fromEntries(fields.map(f => [f.model, f.default !== undefined ? f.default : null]))
    } catch (error) {
      emit('fetch-error', error)
    }
  })
</script>

<template>
  <div class="space-y-4">
    <form-element-group v-model="form" :fields="fields" :errors="errors" class="space-y-2" />

    <template v-if="notifications.length">
      <divider>Benachrichtigungen</divider>
      <div class="space-y-4">
        <div v-for="notification in notifications" :key="notification.alias" class="space-x-2">
          <label class="space-x-2">
            <input v-model="form.notifications" :value="notification.alias" type="checkbox" class="form-checkbox">
            <span>{{ notification.label }}</span>
          </label>
        </div>
      </div>
    </template>

    <div class="flex justify-between items-center">
      <button class="button cancel" @click="emit('cancel')">
        Abbrechen
      </button>
      <submit-button :busy="busy" theme="success" class="button" @submit="submit">
        Änderungen speichern
      </submit-button>
    </div>

    <divider>2-Faktor-Authentifizierung</divider>
    <template v-if="form.twoFactorEnabled !== undefined">
      <submit-button class="w-full button" :busy="busy" :theme="form.twoFactorEnabled ? 'error' : 'success'" @submit="form.twoFactorEnabled ? disable2FA() : enable2FA()">
        {{ form.twoFactorEnabled ? 'deaktiveren' : 'aktivieren' }}
      </submit-button>
      <div v-if="!form.twoFactorEnabled" class="rounded bg-success/10 px-4 py-2 text-sm leading-6">
        Die 2-Faktor-Authentifizierung wird mittels OTP (One Time Password) sichergestellt. Sie benötigen dazu eine Authenticator-App auf ihrem Smartphone.
        Etwa <a class="font-bold text-success" href="https://play.google.com/store/apps/details?id=org.liberty.android.freeotpplus" target="_blank">FreeOTP+</a>,
        <a class="font-bold text-success" href="https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2" target="_blank">Google Authenticator</a> oder
        <a class="font-bold text-success" href="https://apps.apple.com/at/app/otp-auth/id659877384" target="_blank">OTP Auth</a>.
      </div>
    </template>
    <confirm
      ref="twoFactorDialog"
      :buttons="[
        { label: '2FA aktivieren', value: true, class: 'success' },
        { label: 'Abbrechen', value: false, class: 'cancel' }
      ]"
      :autofocus="false"
      header-class="text-white bg-success"
    >
      <div class="flex flex-col items-center space-y-4">
        <qr-code v-if="otpUrl" :text="otpUrl" class="w-full" />
        <div>Scanne den Code mit deiner Authentifizierungs-App und gib den 6-stelligen Zahlencode unten ein.</div>
        <verification-code-input ref="codeInput" v-model="code" @complete="codeInput.$el.closest('.confirm-panel')?.querySelector('button').focus()" />
      </div>
    </confirm>

    <confirm
      ref="confirmDialog"
      :buttons="[
        { label: '2FA deaktiveren', value: true, class: 'error' },
        { label: 'Abbrechen', value: false, class: 'cancel' }
      ]"
      header-class="text-white bg-error"
    >
      <div>Soll die 2-Faktor-Authentifizierung deaktiviert werden?</div>
    </confirm>
  </div>
</template>