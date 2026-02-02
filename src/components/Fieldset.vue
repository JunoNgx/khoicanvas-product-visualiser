<script setup lang="ts"> 
import type {
    Colour
} from "@/types";

defineProps<{
    title: string,
    values: Colour[],
    currValue: number | undefined,
    handleValueChange: (newId: number) => void,
    idPrefix: string,
}>();

</script>

<template>
    <fieldset class="Fieldset">
        <legend class="Fieldset__Legend">{{ title }}</legend>
        <div class="Fieldset__InputContainer">
            <div class="Fieldset__RadioButton"
                v-for="item of values"
            >
                <input
                    :key="item.id"
                    :id="`${idPrefix}-${item.id}`"
                    type="radio"
                    value="item.hex"
                    :checked="currValue === item.id"
                    @click="handleValueChange(item.id)"
                />
                <div class="Fieldset__Preview"
                    :style="`background-color: ${item.hex};`"
                />
                <label
                    :for="`${idPrefix}-${item.id}`"
                >{{ item.name }}</label>
            </div>
        </div>
    </fieldset>
</template>

<style lang="css" scoped>
.Fieldset {
    min-width: 300px;
    color: black;

    @media screen and (width < 450px) {
        min-width: 200px;
    }

    .Fieldset__InputContainer {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 0 1rem;

        @media screen and (width < 1000px) {
            grid-template-columns: repeat(2, 1fr);
        }

        @media screen and (width < 450px) {
            min-width: 200px;
            grid-template-columns: repeat(1, 1fr);
        }
    }

    .Fieldset__RadioButton {
        display: flex;
        flex-direction: row;
        gap: 0.5rem;
        align-items: center;

        justify-self: start;
        cursor: pointer;

        input,
        label {
            cursor: pointer;
        }

        label {
            text-align: left;
        }
    }

    .Fieldset__Preview {
        width: 1rem;
        height: 1rem;
        border: 1px dashed black;
    }
}
</style>