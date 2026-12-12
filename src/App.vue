<template>
    <div class="app">
        <HeaderComp :title="`Denoising rough piano takes`" :description="settings.description" />
        <div class="abstract-and-video">
            <div class="abstract">
                <p>
                    A rough take on the keyboard is imperfect: notes are dropped, extra or wrong, and the timing and speed drift. The tool converts a rough take into clean music that still conveys the composer's idea.
                </p>
                <p>
                    Three Transformer networks do it in stages: a time-warp network aligns the take to a beat grid, a lead-sheet network predicts chords and melody, and a generator writes the clean 4 bars. They were trained on synthetic corruption of about 80,000 piano performances.
                </p>
                <p>
                    Below are 13 test samples, each corrupted at a mid and at the maximum distortion (pick it in the tabs). The top row is the original music, the middle row is the corrupted take played with its real timing, and the bottom row is the denoised music.
                </p>
            </div>
        </div>

        <div class="section" v-for="section in sections" :key="section.sectionName">
            <h2 v-html="renderMarkdown(section.sectionName)" :id="section.sectionName"></h2>
            <p 
                class="section-description" 
                v-if="sectionInfoDict[section.sectionName]"
                v-html="renderMarkdown(sectionInfoDict[section.sectionName].description)"
            ></p>
            <div class="section-content" v-if="isSection(section)">
                <TabSwitcher :files="section.items" @select="(file) => handleFileSelect(file, section.sectionName)" 
                    @click="(itemName) => handleFileSwitcherClick(section.sectionName, itemName)"
                    :selectedFile="selectedItems[section.sectionName]" :ref="(el)=>dictRefCallback(el, tabSwitchers, section.sectionName)">
                    <PianorollEditor 
                        :ref="(el)=>dictRefCallback(el, editors, section.sectionName)"
                        class="editor" 
                        :minPitch="21" 
                        :maxPitch="108" 
                        :editable="false"
                    ></PianorollEditor>
                </TabSwitcher>
            </div>
            <div class="section-content" v-else>
                <TabSwitcher :files="section.items" @select="(file) => handleGroupFileSelect(file, section)" 
                    @click="(itemName) => handleFileSwitcherClick(section.sectionName, itemName)"
                    :selectedFile="selectedItems[section.sectionName]" :ref="(el)=>dictRefCallback(el, tabSwitchers, section.sectionName)">
                    <EditorGroup 
                        :ref="(el)=>dictRefCallback(el, editors, section.sectionName)"
                        class="editor-group"
                        :names="section.groupMembers"
                    />
                </TabSwitcher>
            </div>
        </div>
        <SettingsPanel />
        <FooterComp />
    </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
import { marked } from 'marked'
import PianorollEditor from './components/PianorollEditor.vue'
import HeaderComp from './components/HeaderComp.vue'
import TabSwitcher from './components/TabSwitcher.vue'
import EditorGroup from './components/EditorGroup.vue'
import FooterComp from './components/FooterComp.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import { useStore } from '@/stores/bpmStore'
import { player } from './player'

const tabSwitchers = ref<Record<string, any>>({})
const editors = ref<Record<string, InstanceType<typeof PianorollEditor> | InstanceType<typeof EditorGroup>>>({})
const selectedItems = ref<Record<string, string>>({})

const dictRefCallback = <T>(el: T | null, dict: Record<string, any>, key: string) => {
    console.log('dictRefCallback', el, dict, key)
    if (el) {
        dict[key] = el
    } else {
        delete dict[key]
    }
}

function isSection(section: Section | GroupedSection): section is Section {
    return !('groupMembers' in section);
}

type Section = { sectionName: string, items: string[] }
type GroupedSection = { sectionName: string, items: string[], groupMembers: string[] }
const sections = ref<(Section | GroupedSection)[]>([])


function handleFileSelect(itemName: string, sectionName: string, groupName?: string) {
    console.log('handleFileSelect', itemName, sectionName, groupName)
    let path: string
    if (groupName) {
        path = `resource/${sectionName}/${groupName}/${itemName}.mid`
    } else {
        path = `resource/${sectionName}/${itemName}.mid`
    }
    (editors.value[sectionName] as InstanceType<typeof PianorollEditor>).loadMidiFile(path)
    selectedItems.value[sectionName] = itemName
}

async function handleGroupFileSelect(itemName: string, section: GroupedSection) {
    console.log('handleGroupFileSelect', itemName, section)
    const groupIndex = sections.value.indexOf(section)
    if (groupIndex === -1) return
    
    const editorGroup = editors.value[section.sectionName]
    if (!editorGroup) return

    selectedItems.value[section.sectionName] = itemName

    // for (const memberName of section.groupMembers) {
    //     const path = `resource/${section.sectionName}/${memberName}/${itemName}.mid`
    //     await editorGroup.loadMidiFile(memberName, path)
    // }

    // concurrently load the midi files
    await Promise.all(section.groupMembers.map(async (memberName) => {
        const path = `resource/${section.sectionName}/${memberName}/${itemName}.mid`
        await editorGroup.loadMidiFile(memberName, path)
    }))
}

let listJson: Record<string, { dirs: string[], files: string[] }> | null = null

async function ls(path: string) {
    return listJson![path]
}

function itemNameTrim(name: string) {
    // replaces some_text_0063000.mid with some_text_0063000
    return name.replace(/\.mid$/, '')
}

// Add settings type
interface SectionSettings {
    name: string
    description: string
    order: number
    groups?: string[]       // order of the rows of a grouped section
    items?: string[]        // order of the tabs
}

const settings = ref<{
    title: string
    description: string
    sections: SectionSettings[]
}>({title: "", description: "", sections: []})

const sectionInfoDict = ref<Record<string, SectionSettings>>({})

// Add markdown rendering function
function renderMarkdown(text: string): string {
    return marked(text, { breaks: true })
}

const store = useStore()


watch(() => store.bps, (newBps) => {
    for (const editor of Object.values(editors.value)) {
        editor.setBps(newBps)
    }
})


onMounted(async () => {
    listJson = await fetch('resource/list.json').then(res => res.json())
    // Load settings
    const settingsResponse = await fetch('resource/settings.json')
    if (settingsResponse.ok) {
        const payload = await settingsResponse.json()
        settings.value = payload
    }

    for (const section of settings.value.sections) {
        sectionInfoDict.value[section.name] = section
    }

    const sectionNames = (await ls('.')).dirs
    // sections.value = await Promise.all(res.dirs.map(async (dir: string) => ({ dir, items: (await ls(`midi/${dir}`)).files})))
    
    const sectionToOrderMap = new Map<string, number>()
    // default order is 0
    for (const sectionName of sectionNames) {
        sectionToOrderMap.set(sectionName, 0)
    }

    for (const section of settings.value.sections) {
        sectionToOrderMap.set(section.name, section.order)
    }

    const sortedSections = sectionNames.sort((a, b) => sectionToOrderMap.get(a)! - sectionToOrderMap.get(b)!)
    
    const urlParams = new URLSearchParams(window.location.hash.slice(1))
    const sectionNameFromUrl = urlParams.get('section')
    const itemNameFromUrl = urlParams.get('item')

    for (const sectionName of sortedSections) {
        const lsResult = await ls(`${sectionName}`)
        
        if (lsResult.dirs.length > 0) {
            const groupOrder = sectionInfoDict.value[sectionName]?.groups ?? []
            const rank = (name: string) => groupOrder.includes(name) ? groupOrder.indexOf(name) : groupOrder.length
            const memberNames = [...lsResult.dirs].sort((a, b) => rank(a) - rank(b))
            const allItems = new Set<string>()
            for (const memberName of memberNames) {
                for (const item of (await ls(`${sectionName}/${memberName}`)).files) {
                    allItems.add(itemNameTrim(item))
                }
            }
            if (sectionNameFromUrl && itemNameFromUrl && sectionNameFromUrl == sectionName) {
                selectedItems.value[sectionName] = itemNameFromUrl
            } else {
                selectedItems.value[sectionName] = Array.from(allItems)[0]
            }
            const itemOrder = sectionInfoDict.value[sectionName]?.items ?? []
            const itemRank = (name: string) => itemOrder.includes(name) ? itemOrder.indexOf(name) : itemOrder.length
            const orderedItems = Array.from(allItems).sort((a, b) => itemRank(a) - itemRank(b))
            if (!(sectionNameFromUrl && itemNameFromUrl && sectionNameFromUrl == sectionName)) {
                selectedItems.value[sectionName] = orderedItems[0]
            }
            sections.value.push({ sectionName, items: orderedItems, groupMembers: memberNames })
        } else {
            if (sectionNameFromUrl && itemNameFromUrl && sectionNameFromUrl == sectionName) {
                selectedItems.value[sectionName] = itemNameFromUrl
            } else {
                selectedItems.value[sectionName] = itemNameTrim(lsResult.files[0])
            }
            sections.value.push({ sectionName, items: lsResult.files.map(itemNameTrim) })
        }
    }

});

function nextTick(fn: () => void) {
    setTimeout(fn, 0)
}


watch(() => store.volume, (newVolume) => {
    player.setVolume(newVolume)
})

</script>

<style scoped>
:deep(a) {
    color: #58a6ff;
    text-decoration: none;
}

:deep(a:hover) {
    text-decoration: underline;
}

.app {
    flex-direction: column;
    padding-bottom: 20px;
}

.editor-container {
    flex: 1;
    min-height: 0;
    padding: 20px;
}

.editor {
    height: 300px;
}

h2 {
    padding: 20px 80px;
}

.section-content {
    padding: 0 60px;
}

.section-description {
    padding: 0px 140px 20px 140px;
    margin: -10px 0 20px 0;
    color: rgba(255, 255, 255, 0.7);
    font-size: 14px;
}
.section{
    margin: 100px 0;
}

.abstract {
    padding: 0 60px;
    color: rgba(255, 255, 255, 0.7);
    font-size: 18px;
    flex: 1;
}

.youtube-video {
    display: block;
}

.abstract-and-video {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    max-width: 1000px;
    margin: 0 auto;
}
</style>