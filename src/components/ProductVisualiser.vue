<script setup lang="ts">
import { ref } from 'vue';
import colours from '../data/colours';

const currMainBodyColourId = ref(3);
const currFlapColourId = ref(4);
const currButtonColourId = ref(7);

const handleMainBodyColourChange = (newId: number) => {
    currMainBodyColourId.value = newId;
};

const handleFlapColourChange = (newId: number) => {
    currFlapColourId.value = newId;
};

const handleButtonColourChange = (newId: number) => {
    currButtonColourId.value = newId;
};

</script>

<template>
    <section class="Visualiser">
        <div class="Preview">

        </div>

        <div class="Config">
            <fieldset class="Fieldset">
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
    min-width: 400px;
    min-height: 50vh;
    border: 4px solid black;
    background-color: white;
    align-self: center;
}

.Fieldset {
    min-width: 300px;
    color: #242424;

    .Fieldset__InputContainer {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
    }

    .Fieldset__RadioButton {
        justify-self: start;
        cursor: pointer;

        input,
        label {
            cursor: pointer;
        }
    }

    @media screen and (width < 480px) {
        
    }
}
</style>