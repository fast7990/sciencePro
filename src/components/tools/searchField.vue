<template>
  <el-card class="search-card" :body-style="{ padding: 0 }">
    <div slot="header" class="clearfix search-header" @click="handleClick">
      <span>{{ title }}</span>
      <i v-if="showMyField" class="icon el-icon-minus" />
      <i v-else class="icon el-icon-plus" />
    </div>
    <slot name="nohide" />
    <el-collapse-transition>
      <div v-show="showMyField">
        <div class="body"> <!-- To fix element collapse transition bug. -->
          <slot />
        </div>
      </div>
    </el-collapse-transition>
    <slot name="button" />
  </el-card>
</template>

<script>
export default {

  props: {
    title: {
      type: String,
      required: false,
      default: '条件检索'
    },
    showField: {
      type: Boolean,
      required: false,
      default: false
    }
  },
  data: () => ({
    showMyField: true
  }),
  mounted() {
    this.showMyField = this.showField
  },

  methods: {
    handleClick() {
      this.showMyField = !this.showMyField
    }
  }
}
</script>
