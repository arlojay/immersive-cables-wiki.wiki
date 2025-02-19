# Events

## Immersive Cables has three primary events.
> Note: `<direction>` is the direction relative to the block in which an event is received. It can be `north`, `south`, `east`, `west`, `up`, or `down`. For example, "cables:add_power/down" will trigger on a block when a switch is activated below it.

### `cables:add_power/<direction>`
* When a block receives power.
> It is safe to run `cables:add_power/<direction>` and `cables:remove_power/<direction>` in this state.

### `cables:remove_power/<direction>`
* When a block loses power.
> It is safe to run `cables:add_power/<direction>` and `cables:remove_power/<direction>` in this state.

### `cables:update_connections`
* When a block needs to be updated. In block events, reset state and check nearby blocks to make sure the current state is correct.
> It is safe to run `cables:add_power/<direction>` and `cables:remove_power/<direction>` in this state.

# Tags

## Immersive Cables reads block tags to find out whether or not a block is connectable and/or emitting power.

### `cables:connectable/<direction>`
* Whether or not the block face is connectable from a direction.

### `cables:powering/<direction>`
* Whether or not the block face is currently powering in a direction.