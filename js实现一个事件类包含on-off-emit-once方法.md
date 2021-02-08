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


        class observes{
          constructor(){
            this.obj={}
            this.on=function(name,fn){
              if(!this.obj[name]){
                this.obj[name] = []
              }
              this.obj[name].push(fn)
            }

            this.off=function(name,fn){
              if(this.obj[name]){
                if(fn){
                  let index = this.obj[name].indexOf(fn);
                        if(index > -1){
                            this.obj[name].splice(index,1);
                        }
                    }else{
                        this.obj[name].length = 0;
                        //设长度为0比obj[name] = []更优，因为如果是空数组则又开辟了一个新空间，设长度为0则不必开辟新空间
                    }
              }
            }

            this.emit = function (name, val) {
                if(this.obj[name]){
                    this.obj[name].map((fn)=>{
                    fn(val);
                    });
                }
            }
          }
        }
