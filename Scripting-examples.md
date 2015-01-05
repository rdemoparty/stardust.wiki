### Rocket "brain" sample, accelerating to a max speed in a certain time

```
function init(entity) {
	entity.setFloat("t", 0);
	entity.setFloat("timeToReachFullVelocity", 2);  // seconds
}

function update(entity, elapsedSeconds) {
	local t = entity.getFloat("t");
	local timeToReachFullVelocity = entity.getFloat("timeToReachFullVelocity")

	local vx = 0;
	local vy = 0;

	t = t + elapsedSeconds
	if t < timeToReachFullVelocity then
		vx = easeInCubic(t, timeToReachFullVelocity, 0, maxVelocityX);
		vy = easeInCubic(t, timeToReachFullVelocity, 0, maxVelocityY);
	else
		vx = maxVelocityX;
		vy = maxVelocityY;
	end
}
```