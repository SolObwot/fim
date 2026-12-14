<script setup lang="ts">
import { usePage } from '@inertiajs/vue3';

const name = usePage().props.name;
</script>

<template>
    <div class="flex size-8 items-center justify-center rounded-[3px] bg-[#0F2A1D] text-[12px] font-extrabold tracking-[0.08em] text-white">
        FIM
    </div>
    <div class="ml-1 grid flex-1 text-left text-sm">
        <span class="mb-0.5 truncate leading-tight font-semibold text-[#14231B]">{{ name }}</span>
    </div>
</template>
