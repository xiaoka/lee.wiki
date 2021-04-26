所谓DCI架构，就是对象的Data数据、对象使用的Context场景、对象的Interactions交互，Data、Context、Interactions 简称DCI。
Roles

、、、DCI架构的核心思想是在描述对象的时候，不再强调类或者POJO，而是强调，对象是由Roles来组合组装行为。

Data

DCI架构中的数据就是实体对象中的数据。

Context

Context掌握了在一个交互场景中角色与一个特定对象实例的关系映射。·

Interactions

交互是作为场景实现的方法，寻找场景中相关的角色，然后激活调用其领域方法。