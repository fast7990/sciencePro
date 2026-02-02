<template>
  <div>
    <div v-if="position === 'btnField'" class="button-field">
      <el-button
        v-for="(item, index) in authButton.btnField"
        :key="index"
        :type="item.type"
        :size="item.size"
        @click="handleClick(item)"
      >{{ item.label }}</el-button>
    </div>
  </div>
</template>
<script>
import { mapGetters } from 'vuex'
export default {
  props: {
    position: {
      type: String,
      required: true,
      default: 'list'
    }
  },
  data() {
    return {
      time: null,
      checkList: [],
      configList: []
    }
  },
  computed: {
    ...mapGetters(['authButton'])
  },
  methods: {
    // 获取配置
    handleClick(item) {
      this.$emit('handleButton', item)
    }
  }
}

</script>
