<script setup lang="ts">
const { user } = useUser()
const { data } = await useFetch<{ notes: { id: string; title: string; updatedAt: string }[] }>('/api/notes')
</script>

<template>
  <section>
    <h1>{{ user?.firstName }}'s notes</h1>
    <ul>
      <li v-for="note in data?.notes ?? []" :key="note.id">{{ note.title }} · {{ new Date(note.updatedAt).toLocaleDateString() }}</li>
    </ul>
  </section>
</template>
