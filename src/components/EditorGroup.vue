<template>
    <div class="editor-group">
        <div v-for="(name, index) in names" :key="name" class="editor-container">
            <h3 class="editor-title">{{ name }}</h3>
            <PianorollEditor 
                ref="editors"
                class="editor" 
                :minPitch="21" 
                :maxPitch="108"
                @transform="(transform) => handleTransform(transform, index)"
                @focus="() => emit('focus', name)"
            />
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import PianorollEditor from './PianorollEditor.vue';

const props = defineProps<{
    names: string[]
}>();

const emit = defineEmits<{
    (e: 'focus', name: string): void
}>();

function setBps(bps: number|null) {
    // call setBps on all editors
    editors.value.forEach((editor) => {
        editor.setBps(bps)
    })
}

const editors = ref<InstanceType<typeof PianorollEditor>[]>([]);


// Load one file per row, then give all rows the same time scale.
const loadMidiFiles = async (files: string[]) => {
    const lengths = await Promise.all(files.map((file, index) => editors.value[index].loadMidiFile(file)))
    if (lengths.includes(null)) return
    const longest = Math.max(...(lengths as number[]))
    editors.value.forEach((editor) => editor.fitBeats(longest))
}

const handleTransform = (transform: { scaleX: number, shiftX: number }, sourceIndex: number) => {
    if (sourceIndex === -1) return;

    editors.value.forEach((editor, index) => {
        if (index !== sourceIndex) {
            editor.transform(transform, false);
        }
    });
};

function focus() {
    editors.value[0]?.focus()
}

// Expose the loadMidiFiles method to parent components
defineExpose({
    loadMidiFiles,
    setBps,
    focus
});
</script>

<style scoped>
.editor-group {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.editor-container {
    display: flex;
    flex-direction: column;
    gap: 6px;
}

.editor-title {
    margin: 0;
    color: rgba(255, 255, 255, 0.9);
    font-size: 16px;
    font-weight: 500;
}

.editor {
    height: clamp(140px, 22vh, 280px);
    border-radius: 12px;
    overflow: hidden;
}
</style>
