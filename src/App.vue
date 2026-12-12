<template>
    <div class="app">
        <HeaderComp title="Denoising rough piano takes" :description="settings.description" />
        <div class="abstract">
            <p>
                A rough take on the keyboard is imperfect: notes are dropped, extra or wrong, and the timing and speed drift. The tool converts a rough take into clean music that still conveys the composer's idea.
            </p>
            <p>
                Three Transformer networks do it in stages: a time-warp network aligns the take to a beat grid, a lead-sheet network predicts chords and melody, and a generator writes the clean 4 bars. They were trained on synthetic corruption of about 80,000 piano performances.
            </p>
            <p>
                Below are {{ samples.length }} samples from the test set, never seen in training. The top row is the original music, the middle row is the corrupted take played with its real timing, and the bottom row is the denoised music. At each distortion level, every corruption strength is at the middle of its range or at its maximum, and the networks are told the same strengths.
            </p>
        </div>

        <main class="player">
            <nav class="sample-list" aria-label="Samples">
                <button
                    v-for="sample in samples"
                    :key="sample.folder"
                    :class="{ active: sample.folder === selectedSample }"
                    :aria-pressed="sample.folder === selectedSample"
                    @click="selectedSample = sample.folder"
                >
                    {{ sample.label }}
                </button>
            </nav>
            <div class="player-content">
                <div class="distortion">
                    <span>Distortion</span>
                    <div class="segmented-control">
                        <button
                            v-for="item in settings.items"
                            :key="item"
                            :class="{ active: item === selectedDistortion }"
                            :aria-pressed="item === selectedDistortion"
                            @click="selectedDistortion = item"
                        >
                            {{ distortionLabel(item) }}
                        </button>
                    </div>
                </div>
                <EditorGroup v-if="settings.groups.length" ref="editorGroup" :names="settings.groups" />
            </div>
        </main>
        <SettingsPanel />
        <FooterComp />
    </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, nextTick } from 'vue'
import HeaderComp from './components/HeaderComp.vue'
import EditorGroup from './components/EditorGroup.vue'
import FooterComp from './components/FooterComp.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import { useStore } from '@/stores/bpmStore'
import { player } from './player'

const settings = ref<{
    description: string
    groups: string[]    // order of the piano roll rows
    items: string[]     // order of the distortion levels
}>({ description: "", groups: [], items: [] })

const samples = ref<{ folder: string, label: string }[]>([])
const selectedSample = ref("")
const selectedDistortion = ref("")
const editorGroup = ref<InstanceType<typeof EditorGroup> | null>(null)

const store = useStore()

function distortionLabel(item: string) {
    const word = item.replace(' distortion', '')
    return word.charAt(0).toUpperCase() + word.slice(1)
}

watch([selectedSample, selectedDistortion], async () => {
    await nextTick()
    const folder = `resource/${selectedSample.value}`
    await editorGroup.value?.loadMidiFiles(
        settings.value.groups.map((group) => `${folder}/${group}/${selectedDistortion.value}.mid`),
    )
})

watch(() => store.bps, (newBps) => editorGroup.value?.setBps(newBps))

watch(() => store.volume, (newVolume) => player.setVolume(newVolume))

onMounted(async () => {
    const list = await fetch('resource/list.json', { cache: 'no-cache' }).then(response => response.json())
    settings.value = await fetch('resource/settings.json', { cache: 'no-cache' }).then(response => response.json())
    const folders: string[] = [...list['.'].dirs].sort((a, b) => a.localeCompare(b, undefined, { numeric: true }))
    samples.value = folders.map((folder) => ({ folder, label: `Sample ${folder.match(/\d+$/)![0]}` }))
    selectedSample.value = folders[0]
    selectedDistortion.value = settings.value.items[0]
})
</script>

<style scoped>
.app {
    flex-direction: column;
    padding-bottom: 20px;
}

.abstract {
    max-width: 1000px;
    margin: 0 auto;
    padding: 0 60px;
    color: rgba(255, 255, 255, 0.7);
    font-size: 18px;
}

.player {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding: 24px 60px;
}

.sample-list {
    display: flex;
    flex-direction: column;
    flex-shrink: 0;
    padding: 8px 0;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    background: rgba(0, 0, 0, 0.4);
}

.sample-list button {
    margin: 0;
    padding: 8px 20px;
    border: none;
    border-radius: 0;
    background: transparent;
    color: rgba(255, 255, 255, 0.8);
    font-size: 14px;
    text-align: left;
    white-space: nowrap;
    cursor: pointer;
}

.sample-list button:hover,
.segmented-control button:hover {
    background: rgba(255, 255, 255, 0.1);
}

.sample-list button.active,
.segmented-control button.active {
    background: rgba(255, 255, 255, 0.22);
    color: white;
}

.player-content {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.distortion {
    display: flex;
    align-items: center;
    gap: 12px;
    color: rgba(255, 255, 255, 0.8);
    font-size: 14px;
}

.segmented-control {
    display: inline-flex;
    overflow: hidden;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 999px;
}

.segmented-control button {
    width: 80px;
    height: 32px;
    margin: 0;
    padding: 0;
    border: none;
    border-radius: 0;
    background: transparent;
    color: rgba(255, 255, 255, 0.8);
    cursor: pointer;
}

.segmented-control button + button {
    border-left: 1px solid rgba(255, 255, 255, 0.3);
}

@media (max-width: 720px) {
    .abstract {
        padding: 0 16px;
    }

    .player {
        flex-direction: column;
        align-items: stretch;
        padding: 16px;
    }

    .sample-list {
        flex-direction: row;
        flex-wrap: wrap;
        padding: 4px;
    }

    .sample-list button {
        border-radius: 8px;
    }
}
</style>
