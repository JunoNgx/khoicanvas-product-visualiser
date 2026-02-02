<script setup lang="ts">
import { computed, ref } from 'vue';
import colours from '@/data/colours';
import Fieldset from '@/components/Fieldset.vue';

const currMainBodyColourId = ref(3);
const currFlapColourId = ref(4);
const currPouchColourId = ref(6);
const currButtonColourId = ref(7);

const currMainBodyColour = computed(() => {
    const col = colours.find(col => col.id === currMainBodyColourId.value);
    return col?.hex;
});
const currFlapColour = computed(() => {
    const col = colours.find(col => col.id === currFlapColourId.value);
    return col?.hex;
});
const currPouchColour = computed(() => {
    const col = colours.find(col => col.id === currPouchColourId.value);
    return col?.hex;
});
const currButtonColour = computed(() => {
    const col = colours.find(col => col.id === currButtonColourId.value);
    return col?.hex;
});

const handleMainBodyColourChange = (newId: number) => {
    currMainBodyColourId.value = newId;
};

const handleFlapColourChange = (newId: number) => {
    currFlapColourId.value = newId;
};

const handlePouchColourChange = (newId: number) => {
    currPouchColourId.value = newId;
};

const handleButtonColourChange = (newId: number) => {
    currButtonColourId.value = newId;
};

</script>

<template>
    <section class="Visualiser">
        <div class="Preview">
            <div class="Preview__MainBody"
                :style="`background-color: ${currMainBodyColour};`"
            >
                <div class="Preview__Handle"
                    :style="`border-color: ${currMainBodyColour};`"
                />
                <div class="Preview__Flap"
                    :style="`background-color: ${currFlapColour};`"
                />
                <div class="Preview__Buttons">
                    <div class="Preview__Button"
                        :style="`background-color: ${currButtonColour};`"
                    />
                    <div class="Preview__Button"
                        :style="`background-color: ${currButtonColour};`"
                    />
                </div>
                <div class="Preview__Pouch"
                    :style="`background-color: ${currPouchColour};`"
                />
            </div>
        </div>

        <div class="Config">
            <Fieldset
                title="Main body colour"
                :values="colours"
                :currValue="currMainBodyColourId"
                :handleValueChange="handleMainBodyColourChange"
                id-prefix="main-body-input-colour"
            />
            <Fieldset
                title="Flap colour"
                :values="colours"
                :currValue="currFlapColourId"
                :handleValueChange="handleFlapColourChange"
                id-prefix="flap-input-colour"
            />
            <Fieldset
                title="Buttons colour"
                :values="colours"
                :currValue="currButtonColourId"
                :handleValueChange="handleButtonColourChange"
                id-prefix="button-input-colour"
            />
            <Fieldset
                title="Pouch colour"
                :values="colours"
                :currValue="currPouchColourId"
                :handleValueChange="handlePouchColourChange"
                id-prefix="pouch-input-colour"
            />
            <!-- <fieldset class="Fieldset">
                <legend class="Fieldset__Legend">Main body colour</legend>
                <div class="Fieldset__InputContainer">
                    <div class="Fieldset__RadioButton"
                        v-for="col of colours"
                    >
                        <input
                            :key="col.id"
                            :id="`main-body-input-colour-${col.id}`"
                            type="radio"
                            value="col.hex"
                            :checked="currMainBodyColourId === col.id"
                            @click="handleMainBodyColourChange(col.id)"
                        />
                        <label
                            :for="`main-body-input-colour-${col.id}`"
                        >{{ col.name }}</label>
                    </div>
                </div>
            </fieldset>

            <fieldset class="Fieldset">
                <legend class="Fieldset__Legend">Flap colour</legend>
                <div class="Fieldset__InputContainer">
                    <div class="Fieldset__RadioButton"
                        v-for="col of colours"
                    >
                        <input
                            :key="col.id"
                            :id="`flap-input-colour-${col.id}`"
                            type="radio"
                            value="col.hex"
                            :checked="currFlapColourId === col.id"
                            @click="handleFlapColourChange(col.id)"
                        />
                        <label
                            :for="`flap-input-colour-${col.id}`"
                        >{{ col.name }}</label>
                    </div>
                </div>
            </fieldset>

            <fieldset class="Fieldset">
                <legend class="Fieldset__Legend">Button colour</legend>
                <div class="Fieldset__InputContainer">
                    <div class="Fieldset__RadioButton"
                        v-for="col of colours"
                    >
                        <input
                            :key="col.id"
                            :id="`button-input-colour-${col.id}`"
                            type="radio"
                            value="col.hex"
                            :checked="currButtonColourId === col.id"
                            @click="handleButtonColourChange(col.id)"
                        />
                        <label
                            :for="`button-input-colour-${col.id}`"
                        >{{ col.name }}</label>
                    </div>
                </div>
            </fieldset>

            <fieldset class="Fieldset">
                <legend class="Fieldset__Legend">Pouch colour</legend>
                <div class="Fieldset__InputContainer">
                    <div class="Fieldset__RadioButton"
                        v-for="col of colours"
                    >
                        <input
                            :key="col.id"
                            :id="`pouch-input-colour-${col.id}`"
                            type="radio"
                            value="col.hex"
                            :checked="currPouchColourId === col.id"
                            @click="handlePouchColourChange(col.id)"
                        />
                        <label
                            :for="`pouch-input-colour-${col.id}`"
                        >{{ col.name }}</label>
                    </div>
                </div>
            </fieldset> -->
        </div>
    </section>
</template>

<style scoped>
.Visualiser {
    max-width: 1024px;
    min-height: 50vh;
    background-color: #f7f0f0;
    border: 4px solid black;
    box-shadow: 1rem 1rem black;
    padding: 1rem;
    color: #242424;

    display: flex;
    flex-direction: row;
    gap: 1rem;
}

.Preview {
    box-sizing: border-box;
    min-width: 400px;
    min-height: 500px;
    border: 4px solid black;
    background-color: white;
    /* align-self: center;  */
    padding: 6rem;
    display: grid;
    place-items: center;

    .Preview__Handle {
        position: absolute;
        top: -60px;
        left: 50%;
        transform: translateX(-50%);
        width: 100px;
        aspect-ratio: 2/1;
        border: 6px solid #8B4513;
        border-bottom: none;
        border-radius: 50px 50px 0 0;
        margin: 0 auto;
        /* z-index: -1; */
    }

    .Preview__MainBody {
        width: 100%;
        max-height: 100%;
        border: 4px solid #777;
        border-radius: 1rem;
        object-fit: contain;
        aspect-ratio: 1/2;
        position: relative;
        /* z-index: 1; */
    }

    .Preview__Flap {
        width:  100%;
        height: 20%;
        border-radius: 0.8rem 0.8rem 1rem 1rem;
        border-bottom: 4px dashed #777;
    }

    .Preview__Buttons {
        width: 100%;
        height: 12%;
        display: flex;
        justify-content: space-around;
        align-items: center;
    }

    .Preview__Button {
        width: 2rem;
        height: 2rem;
        border-radius: 2rem;
        border: 2px dashed #777;
    }

    .Preview__Pouch {
        width: 100%;
        height: 60%;
        border-bottom-left-radius: 1rem;
        border-bottom-right-radius: 1rem;
        border-top: 4px dashed #777;
        position: absolute;
        bottom: 0;
    }
}
</style>