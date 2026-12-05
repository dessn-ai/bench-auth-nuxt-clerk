<template>
  <header class="bar">
    <strong>Fieldnotes</strong>
    <Show when="signed-out">
      <NuxtLink to="/sign-in">Sign in</NuxtLink>
    </Show>
    <Show when="signed-in">
      <NuxtLink to="/notes">Notes</NuxtLink>
      <UserButton />
    </Show>
  </header>
  <main>
    <NuxtPage />
  </main>
</template>
