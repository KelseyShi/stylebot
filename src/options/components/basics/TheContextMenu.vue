<template>
  <div>
    <h2>{{ t('context_menu') }}</h2>

    <b-form-checkbox v-model="contextMenu" switch>
      {{ t('enable_right_click_menu') }}
    </b-form-checkbox>

    <b-form-group
      :label="t('default_style')"
      label-for="default-css"
      class="mt-3"
    >
      <b-form-textarea
        id="default-css"
        v-model="defaultCss"
        placeholder="border: 1px solid red;"
        rows="3"
        max-rows="6"
        style="width: 720px;"
      ></b-form-textarea>
    </b-form-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';

export default Vue.extend({
  name: 'TheContextMenu',

  computed: {
    contextMenu: {
      get(): boolean {
        return this.$store.state.options['contextMenu'];
      },

      set(value: boolean): void {
        this.$store.dispatch('setOption', { name: 'contextMenu', value });
      },
    },

    defaultCss: {
      get(): string {
        return this.$store.state.options['defaultCss'];
      },

      set(value: string): void {
        this.$store.dispatch('setOption', { name: 'defaultCss', value });
      },
    },
  },
});
</script>
