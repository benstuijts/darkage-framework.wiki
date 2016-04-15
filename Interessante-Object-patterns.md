    var Entity = function(_id, type) {
  return {
    _id: _id,
    x: 0,
    y: 0,
    w: 0,
    h: 0,
    name: '',
    type: type,
    mapToScreen: function() {
      return { 
        x: this.x * this.w,
        y: this.y * this.h
      }
    },
    screenToMap: function() {
      return {
        x: Math.round(this.x / this.w),
        y: Math.round(this.y / this.h)
      }
    },
    move: function(deltaX, deltaY) {
      this.x += deltaX;
      this.y += deltaY;
      return this;
    },
    setName: function(name) {
      this.name = name;
      return this;
    },
    setType: function(type) {
      this.type=type;
      return this;
    },
    destroy: function() {
     console.log(this.type + ' with _id of ' + this._id + ' was destroyed');
     delete Entity.list[this._id];
    }
  }
}
Entity.list = {};
Entity._id = 0;
Entity.create = function(type) {
  var _id = Entity._id++;
  if(Entity.list[_id]) {
    console.log('New entity created with _id of ' + _id);
    return false;
  }
  var entity = Entity(_id, type);
  Entity.list[_id] = entity;
  return entity;
};
Entity.showAllTypes = function() {
  console.log('The following types are ')
 for(_id in Entity.list) {
   console.log(Entity.list[_id].type);
 }
};
Entity.count = function() {
  console.log("There are " + Object.keys(Entity.list).length + " entities..");
}

var Player = function() {
  var player = Entity.create('player');
  return player;
}
var Enemy = function () {
  var enemy = Entity.create('enemy');
  return enemy;
}
var Item = function () {
  var item = Entity.create('item');
  item.quantity = Math.round(Math.random()*100+1);
  return item;
}
player1 = Player()
player2 = Player();
enemies = [], items = [];
for(x=1; x<10;x++) {
  enemies.push(Enemy());
}
for(x=1; x<10;x++) {
  items.push(Item());
}

player1.move(11,5).setName("Ben");
player1.w = 50;
player1.h = 10;
Entity.count();
player2.destroy();
enemies[3].destroy();
Entity.count();
Entity.showAllTypes();
console.log(player1.mapToScreen());
console.log(player1.screenToMap());