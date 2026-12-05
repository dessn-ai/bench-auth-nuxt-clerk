<template>
  <header class="bar">
    <strong>Fieldnotes</strong>
    <SignedOut>
      <NuxtLink to="/sign-in">Sign in</NuxtLink>
    </SignedOut>
    <SignedIn>
      <NuxtLink to="/notes">Notes</NuxtLink>
      <UserButton />
    </SignedIn>
  </header>
  <main>
    <NuxtPage />
  </main>
</template>
