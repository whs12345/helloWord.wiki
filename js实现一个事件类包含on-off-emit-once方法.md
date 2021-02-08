######## js 实现一个事件类，包含 on/off/emit/once 方法

      function Events(){
        this._events={}
      }
      Events.prototype.on=function(type,fun){
          if(!this._events[type]){
            this._events[type] = []
          }
          this._events[type].push(fun)
        }

        Events.prototype.off=function(type,fun){
          if(!this._events[type]){
            return
          }
          if(!fun){
            this._events[type] = undefined
            return
          }
          var index = this._events[type].indexOf(fun);
          this._events[type].splice(index,1)
        }

        Events.prototype.emit=function(type){
          if(!this._events[type]){
            return
          }
          this._events[type].forEach(fun=>fun())
        }

        Events.prototype.once=function(type,fun){
          var _=this;
          var _fun=()=>{
            fun.applay(_,argments);
            this.off(type)
          }
          this.on(type,_fun)
        }
