<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import { dashboard, login } from '@/routes';

const modules = [
    {
        eyebrow: 'NURSERY OPERATIONS',
        title: 'SeedTrace',
        description:
            'Trace seed lots from collection through nursery production, maintaining provenance and inventory at every stage.',
        action: 'Open SeedTrace',
        accent: 'border-t-[#1C4230]',
    },
    {
        eyebrow: 'FIELD OPERATIONS · PREVIEW',
        title: 'Plantation',
        description:
            'Plan field activities and monitor plantation health with clear operational records across every planting area.',
        action: 'Explore Plantation',
        accent: 'border-t-[#8F6B3E]',
    },
    {
        eyebrow: 'CARBON MONITORING · PREVIEW',
        title: 'Carbon MRV',
        description:
            'Bring measurement, reporting, and verification into a consistent evidence trail for project-scale carbon work.',
        action: 'Explore Carbon MRV',
        accent: 'border-t-[#244F4B]',
    },
];
</script>

<template>
    <Head title="Forest Inventory Manager">
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
        <link
            href="https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,400;6..72,500&family=Instrument+Sans:wght@400;500;600;700&display=swap"
            rel="stylesheet"
        />
    </Head>

    <div class="min-h-screen bg-[#F6F5EF] text-[#14231B]">
        <header class="sticky top-0 z-50 h-16 border-b border-[#DCDAD1] bg-[#FBFBF8]/95 backdrop-blur-sm">
            <nav
                class="mx-auto flex h-full max-w-[1280px] items-center justify-between px-6 lg:px-12"
                aria-label="Primary navigation"
            >
                <a href="#" class="flex items-center gap-2.5" aria-label="Forest Inventory Manager home">
                    <span class="text-[15px] font-extrabold tracking-[0.08em]">FIM</span>
                    <span class="hidden text-[13px] text-[#46544D] sm:inline">Forest Inventory Manager</span>
                </a>

                <div class="flex items-center gap-5 text-[13px] font-medium sm:gap-7">
                    <a
                        href="#platform"
                        class="hidden text-[#14231B] transition-colors hover:text-[#1C4230] sm:inline"
                    >
                        Platform
                    </a>
                    <a
                        href="#contact"
                        class="hidden text-[#14231B] transition-colors hover:text-[#1C4230] sm:inline"
                    >
                        Contact
                    </a>
                    <Link
                        :href="$page.props.auth.user ? dashboard() : login()"
                        class="inline-flex h-9 items-center gap-3 rounded border border-[#DCDAD1] bg-white px-3.5 text-[13px] font-semibold text-[#14231B] transition-colors hover:border-[#BDBAB0] hover:bg-[#F6F5EF] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1C4230]"
                    >
                        <span>Client portal</span>
                        <span aria-hidden="true">↗</span>
                    </Link>
                </div>
            </nav>
        </header>

        <main>
            <section
                class="relative flex min-h-[440px] items-center overflow-hidden bg-[url('https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=2000&q=88')] bg-cover bg-[center_58%]"
                aria-labelledby="hero-title"
            >
                <div
                    class="absolute inset-0"
                    style="
                        background: linear-gradient(
                            90deg,
                            rgba(11, 29, 20, 0.92) 0%,
                            rgba(11, 29, 20, 0.65) 55%,
                            rgba(11, 29, 20, 0.25) 100%
                        );
                    "
                ></div>
                <div class="relative mx-auto w-full max-w-[1280px] px-6 py-16 lg:px-12">
                    <div class="max-w-[680px] text-white">
                        <p class="mb-5 text-[11px] font-semibold uppercase tracking-[0.12em] text-white/75">
                            Forest operations platform
                        </p>
                        <h1
                            id="hero-title"
                            class="font-['Newsreader'] text-[48px] leading-[1.05] font-normal tracking-[-0.025em] sm:text-[64px]"
                        >
                            Forest Inventory Manager
                        </h1>
                        <p class="mt-6 max-w-[530px] text-[18px] leading-[1.5] text-white/90">
                            A connected record of forest operations,<br class="hidden sm:block" />
                            from the nursery to the field.
                        </p>
                        <a
                            href="#platform"
                            class="mt-8 inline-flex h-11 items-center gap-4 rounded-[4px] bg-[#E4E8D5] px-5 text-[13px] font-semibold text-[#142B1E] transition-colors hover:bg-[#F2F4E8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white"
                        >
                            <span>Explore FIM</span>
                            <span aria-hidden="true">↓</span>
                        </a>
                    </div>
                </div>
            </section>

            <section id="platform" class="mx-auto max-w-[1280px] px-6 py-16 lg:px-12 lg:py-20">
                <h2
                    class="font-['Newsreader'] text-[32px] leading-[1.2] font-normal tracking-[-0.015em] text-[#14231B]"
                >
                    The FIM platform
                </h2>

                <div class="mt-8 grid grid-cols-1 gap-6 lg:grid-cols-3">
                    <article
                        v-for="module in modules"
                        :key="module.title"
                        :class="[
                            'group flex min-h-[260px] flex-col rounded-[4px] border border-t-2 border-[#DCDAD1] bg-[#FBFBF8] p-6 transition-all duration-180 ease-out hover:-translate-y-0.5 hover:border-[#BDBAB0]',
                            module.accent,
                        ]"
                    >
                        <p class="text-[11px] font-semibold leading-[1.4] tracking-[0.08em] text-[#637069]">
                            {{ module.eyebrow }}
                        </p>
                        <h3
                            class="mt-2 font-['Newsreader'] text-[28px] leading-[1.2] font-normal tracking-[-0.01em] text-[#14231B]"
                        >
                            {{ module.title }}
                        </h3>
                        <p class="mt-3 mb-7 max-w-[320px] text-[14px] leading-[1.6] text-[#46544D]">
                            {{ module.description }}
                        </p>
                        <Link
                            :href="$page.props.auth.user ? dashboard() : login()"
                            class="mt-auto flex items-center justify-between border-t border-[#E6E4DC] pt-4 text-[13px] font-semibold text-[#14231B] transition-colors hover:text-[#1C4230] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#1C4230]"
                        >
                            <span>{{ module.action }}</span>
                            <span
                                class="transition-transform duration-180 group-hover:translate-x-0.5 group-hover:-translate-y-0.5"
                                aria-hidden="true"
                            >
                                ↗
                            </span>
                        </Link>
                    </article>
                </div>
            </section>
        </main>

        <footer id="contact" class="border-t border-[#DCDAD1] bg-[#EFECE4]">
            <div
                class="mx-auto grid max-w-[1280px] grid-cols-1 gap-10 px-6 py-12 md:grid-cols-2 md:gap-12 lg:px-12"
            >
                <section>
                    <h2
                        class="font-['Newsreader'] text-[20px] leading-[1.3] font-normal tracking-[-0.01em] text-[#14231B]"
                    >
                        About FIM
                    </h2>
                    <p class="mt-4 max-w-[520px] text-[14px] leading-[1.7] text-[#46544D]">
                        Forest Inventory Manager gives nurseries and field teams a reliable,
                        connected way to record, review, and improve forest operations.
                    </p>
                </section>

                <section>
                    <h2
                        class="font-['Newsreader'] text-[20px] leading-[1.3] font-normal tracking-[-0.01em] text-[#14231B]"
                    >
                        Contact
                    </h2>
                    <Link
                        :href="$page.props.auth.user ? dashboard() : login()"
                        class="mt-4 inline-flex border-b border-[#14231B] pb-1 text-[13px] font-semibold text-[#14231B] transition-colors hover:text-[#1C4230] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#1C4230]"
                    >
                        <span>Existing clients can open the client portal ↗</span>
                    </Link>
                </section>
            </div>
        </footer>
    </div>
</template>
