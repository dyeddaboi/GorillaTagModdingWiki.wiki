## OnPlayerSpawned()
When another method is used as a parameter to this the method, it will run when the main scene is loaded. This is usually used as an alternative to Utilla's "GameInitialized" event.
```cs
void Start()
{
    GorillaTagger.OnPlayerSpawned(OnGameInit)
}

void OnGameInit()
{
    //Code to run here
}
```
## Instance
This is a reference to the Instance of GorillaTagger that's on the local player's rig, this is used to access all of the references contained such as hand positions and current tag state. Can also be used to find the position of the player, though it is recommended to use the main camera transform for a more accurate position instead.
```cs
Vector3 PlayerPos;

void ExampleMethod()
{
    PlayerPos = GorillaTagger.Instance.transform.position;
}
```
## CurrentStatus
Gets the current tag state, whether that be Lava, Rock, Ice or Untagged. Uses the enumerator at GorillaTagger.StatusEffect.
```cs
void Update()
{
    if (GorillaTagger.Instance.currentStatus == GorillaTagger.StatusEffect.Dead)
    {
        OnDead();
    }
}
```
## headCollider
Gets the collider used for physics calculations on the head, should typically only be used to get the position of the head or for detecting if the player is touching the head.
```cs
Vector3 HeadPos;

void ExampleMethod()
{
    HeadPos = GorillaTagger.Instance.headCollider.transform.position;
}
```
(WIP)