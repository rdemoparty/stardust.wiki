### Rocket "brain" sample, accelerating to a max speed in a certain time

```
function init(entity) {
	entity.setFloat("t", 0);
	-- in seconds
	entity.setFloat("timeToReachFullVelocity", 2)
}

function update(entity, elapsedSeconds) {
	local t = entity.getFloat("t");
	local timeToReachFullVelocity = entity.getFloat("timeToReachFullVelocity")

    -- velocity on x axis
	local vx = 0

    -- velocity on y axis
	local vy = 0

	t = t + elapsedSeconds
	if t < timeToReachFullVelocity then
		vx = easeInCubic(t, timeToReachFullVelocity, 0, maxVelocityX);
		vy = easeInCubic(t, timeToReachFullVelocity, 0, maxVelocityY);
	else
		vx = maxVelocityX;
		vy = maxVelocityY;
	end

    -- update object position with the calculated velocity and store it in the entity

	local positionX, positionY = entity:getPosition()

	positionX = positionX + vx * elapsedSeconds 
	positionY = positionY + vy * elapsedSeconds

	entity:setPosition(positionX, positionY)

}
```