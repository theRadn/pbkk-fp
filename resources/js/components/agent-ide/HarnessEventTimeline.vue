<script setup lang="ts">
import { ref } from 'vue';

type ToolArgItem = { label: string; value: string };

type TurnEventItem = {
    id: number;
    kind: string;
    message: string;
    exit_code: number | null;
    duration_ms: number | null;
    time_ms: number | null;
};

type Step = {
    turn: number;
    state: 'thinking' | 'running_tool' | 'done' | 'recovered' | 'error';
    icon: string;
    actionLabel: string;
    targetBadge: string | null;
    metaText: string | null;
    subText: string | null;
    friendlyNote: string | null;
    command: string | null;
    args?: ToolArgItem[];
    deferredNote: string | null;
    output: string | null;
    startedAtMs: number | null;
    durationMs: number | null;
    eventCount?: number;
    exitCodes?: number[];
    turnEvents?: TurnEventItem[];
};

defineProps<{
    steps: Step[];
    clock: number;
    isStepOpen: (step: Step) => boolean;
    toggleStep: (step: Step) => void;
}>();

const copiedKey = ref<string | null>(null);

async function copyText(key: string, value: string | null) {
    if (!value || typeof navigator === 'undefined' || !navigator.clipboard) return;
    await navigator.clipboard.writeText(value);
    copiedKey.value = key;
    setTimeout(() => {
        if (copiedKey.value === key) copiedKey.value = null;
    }, 1500);
}

function hasStepBody(step: Step): boolean {
    return !!(
        step.friendlyNote ||
        step.command ||
        step.output ||
        step.subText ||
        step.args?.length ||
        step.turnEvents?.length
    );
}
</script>

<template>
    <ol
        v-if="steps.length"
        class="space-y-1.5"
        aria-label="Langkah pengerjaan agent"
    >
        <li
            v-for="step in steps"
            :key="step.turn"
            class="rounded-lg border transition-colors"
            :class="
                step.state === 'error'
                    ? 'border-rose-500/35 bg-rose-950/15'
                    : step.state === 'thinking' || step.state === 'running_tool'
                      ? 'border-indigo-500/35 bg-[#0e1629]'
                      : step.state === 'recovered'
                        ? 'border-amber-500/25 bg-[#0b1120]/90 hover:border-amber-500/40'
                        : 'border-slate-800/80 bg-[#0b1120] hover:border-slate-700/80'
            "
        >
            <button
                type="button"
                class="flex w-full items-center gap-2 px-2.5 py-1.5 text-left text-[11px]"
                :class="hasStepBody(step) ? 'cursor-pointer' : 'cursor-default'"
                @click="toggleStep(step)"
            >
                <span class="flex h-3.5 w-3.5 shrink-0 items-center justify-center">
                    <i
                        v-if="step.state === 'thinking' || step.state === 'running_tool'"
                        class="fa-solid fa-circle-notch fa-spin text-[11px] text-indigo-400"
                    ></i>
                    <i
                        v-else-if="step.state === 'recovered'"
                        class="fa-solid fa-rotate text-[10px] text-amber-400"
                        title="Penyesuaian otomatis"
                    ></i>
                    <i
                        v-else-if="step.state === 'error'"
                        class="fa-solid fa-circle-xmark text-[11px] text-rose-400"
                    ></i>
                    <i
                        v-else
                        class="fa-solid fa-check text-[10px] text-emerald-400"
                    ></i>
                </span>

                <i
                    :class="[step.icon, 'w-3.5 shrink-0 text-center text-[11px] text-slate-400']"
                    aria-hidden="true"
                ></i>

                <span
                    class="min-w-0 flex-1 truncate overflow-hidden"
                    :class="step.state === 'recovered' ? 'text-slate-300' : 'text-slate-200'"
                >
                    <span class="mr-1 font-mono text-[10px] text-slate-500">#{{ step.turn }}</span>
                    <span>{{ step.actionLabel }}</span>
                    <code
                        v-if="step.targetBadge"
                        class="ml-1.5 inline-block max-w-[160px] truncate overflow-hidden rounded border border-slate-700/70 bg-slate-900 px-1.5 py-0.5 align-bottom font-mono text-[10px] text-indigo-300"
                        >{{ step.targetBadge }}</code
                    >
                    <span v-if="step.metaText" class="ml-1.5 text-[10px] text-slate-400">
                        {{ step.metaText }}
                    </span>
                </span>

                <span
                    v-if="(step.state === 'thinking' || step.state === 'running_tool') && step.startedAtMs"
                    class="shrink-0 font-mono text-[10px] text-indigo-300"
                >
                    {{ Math.max(0, Math.floor((clock - step.startedAtMs) / 1000)) }}s
                </span>
                <span
                    v-else-if="step.durationMs != null"
                    class="shrink-0 font-mono text-[10px] text-slate-500"
                >
                    {{ (step.durationMs / 1000).toFixed(1) }}s
                </span>

                <i
                    v-if="hasStepBody(step)"
                    class="fa-solid fa-chevron-right text-[9px] text-slate-500 transition-transform"
                    :class="{ 'rotate-90': isStepOpen(step) }"
                ></i>
            </button>

            <div
                v-if="step.deferredNote"
                class="border-t border-slate-800/60 px-2.5 py-1 text-[10px] text-amber-300/90"
            >
                <i class="fa-solid fa-clock-rotate-left mr-1"></i>{{ step.deferredNote }}
            </div>

            <div
                v-if="isStepOpen(step) && hasStepBody(step)"
                class="space-y-2 border-t border-slate-800/70 bg-[#070b14] px-2.5 py-2 text-[11px]"
            >
                <p
                    v-if="step.friendlyNote"
                    class="leading-relaxed"
                    :class="step.state === 'error' ? 'text-rose-200' : 'text-slate-300'"
                >
                    {{ step.friendlyNote }}
                </p>
                <p v-else-if="step.subText" class="leading-relaxed text-slate-300">
                    {{ step.subText }}
                </p>

                <div v-if="step.args?.length" class="flex flex-wrap gap-1">
                    <span
                        v-for="arg in step.args"
                        :key="arg.label"
                        class="inline-flex items-center gap-1 rounded border border-slate-800 bg-slate-900/90 px-1.5 py-0.5 font-mono text-[10px]"
                    >
                        <span class="text-slate-500">{{ arg.label }}=</span>
                        <span class="text-slate-200">{{ arg.value }}</span>
                    </span>
                </div>

                <div
                    v-if="step.command"
                    class="flex items-start justify-between gap-2 rounded border border-indigo-500/20 bg-[#0a1020] px-2 py-1 font-mono text-[10px] text-indigo-200"
                >
                    <div class="flex min-w-0 flex-1 items-start gap-1.5">
                        <span class="select-none text-indigo-400">$</span>
                        <span class="min-w-0 flex-1 break-words whitespace-pre-wrap">{{ step.command }}</span>
                    </div>
                    <button
                        type="button"
                        class="shrink-0 rounded px-1 text-[9px] text-slate-400 hover:bg-slate-800 hover:text-slate-200"
                        @click.stop="copyText(`cmd-${step.turn}`, step.command)"
                    >
                        {{ copiedKey === `cmd-${step.turn}` ? 'Tersalin' : 'Salin' }}
                    </button>
                </div>

                <div v-if="step.output" class="space-y-1">
                    <div class="flex items-center justify-between text-[10px] text-slate-500">
                        <span>
                            Output
                            <span v-if="step.exitCodes?.length" class="ml-1 font-mono">
                                (exit: {{ step.exitCodes.join(', ') }})
                            </span>
                        </span>
                        <button
                            type="button"
                            class="rounded px-1 hover:bg-slate-800 hover:text-slate-200"
                            @click.stop="copyText(`out-${step.turn}`, step.output)"
                        >
                            {{ copiedKey === `out-${step.turn}` ? 'Tersalin' : 'Salin' }}
                        </button>
                    </div>
                    <pre
                        class="max-h-52 overflow-auto rounded border border-slate-800/80 bg-slate-950/80 p-2 font-mono text-[10px] leading-relaxed [overflow-wrap:anywhere] whitespace-pre-wrap text-slate-300"
                        >{{ step.output }}</pre>
                </div>

                <details v-if="step.turnEvents?.length" class="group/events">
                    <summary class="cursor-pointer list-none text-[10px] text-slate-400 hover:text-slate-200">
                        <i class="fa-solid fa-stream mr-1 text-[9px]"></i>
                        <span>Jejak event turn ({{ step.turnEvents.length }})</span>
                    </summary>
                    <ul class="mt-1.5 space-y-1 border-l border-slate-800 pl-2.5">
                        <li
                            v-for="ev in step.turnEvents"
                            :key="ev.id"
                            class="rounded bg-slate-950/70 px-2 py-1 text-[10px]"
                        >
                            <div class="flex items-center justify-between gap-2 font-mono text-slate-400">
                                <span class="text-indigo-300">{{ ev.kind }}</span>
                                <span>
                                    <span v-if="ev.exit_code != null">exit {{ ev.exit_code }} · </span>
                                    <span v-if="ev.duration_ms != null">{{ (ev.duration_ms / 1000).toFixed(1) }}s</span>
                                </span>
                            </div>
                            <pre class="mt-0.5 max-h-28 overflow-auto font-mono whitespace-pre-wrap text-slate-300 [overflow-wrap:anywhere]">{{ ev.message }}</pre>
                        </li>
                    </ul>
                </details>
            </div>
        </li>
    </ol>
</template>
