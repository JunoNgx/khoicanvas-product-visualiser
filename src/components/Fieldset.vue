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