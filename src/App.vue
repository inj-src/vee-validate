<script setup>
import { useForm, useField } from 'vee-validate';

const { resetForm, meta } = useForm();
const { value, errorMessage } = useField('username', async v => {
  // stands in for a server-side "is this username taken?" check
  await new Promise(resolve => setTimeout(resolve, 1000));
  return v ? true : 'Username is required';
});
</script>

<template>
  <input v-model="value" placeholder="username" />
  <button type="button" @click="resetForm()">Reset</button>
  <p>error: {{ errorMessage }}</p>
  <p>pending: {{ meta.pending }}</p>
</template>
