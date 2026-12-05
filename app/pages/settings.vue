<script setup lang="ts">
const { user } = useUser()
const { orgRole } = useAuth()
</script>

<template>
  <section>
    <h1>Settings</h1>
    <p>Signed in as {{ user?.primaryEmailAddress?.emailAddress }} ({{ orgRole ?? 'member' }})</p>
  </section>
</template>
