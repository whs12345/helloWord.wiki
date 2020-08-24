1.Vue 项目中解决 V-html 中事件无效问题

html

    <template>
      <div ref="htmlCode">
      </div>
    </template>

js

    import Vue1 from 'vue/dist/vue.esm.js'
    import { baseURL } from 'config'
    export default {
      props: {
        content: {
          type: String
        }
      },
      data () {
        return {
        }
      },
      methods: {
      },
      created () {
      },
      mounted () {
        var MyComponent = Vue1.extend({
          template: `<div>${this.content}</div>`,
          methods: {
            download (batNo) {
              let url = baseURL + '/auth/sms/export/' + batNo
              let link = document.createElement('a')
              link.style.display = 'none'
              link.href = url
              document.body.appendChild(link)
              link.click()
            }
          }
        })
        var component = new MyComponent().$mount()
        // document.getElementById(this.id).appendChild(component.$el)
        this.$refs.htmlCode.appendChild(component.$el)
      }
    }

已验证，可以用，主要是 vue 的支持问题，还有其他方法，待验证
