# EventForge extraction report - i-am-your-beast

source: dump/i-am-your-beast\dump.cs
generated: 2026-12-19T09:45:30 by eventforge 0.1.0

types: 13571   methods: 99240   candidates: 1614   kept: 1614

## Categories

| category | events | best |
|---|---|---|
| ui | 403 | BNG.PointerEvents.OnPointerClick (0.78) |
| impact | 354 | AreaOfEffectDamageCheck.OnTriggerEnter (0.99) |
| progression | 243 | LevelController.CompleteLevel (0.85) |
| combat | 154 | BNG.Projectile.DoRayCastProjectile (0.88) |
| item | 152 | Enemy.EnemyHuman.EquipWeaponPickup (0.95) |
| death | 106 | Enemy.EnemySpawner.TriggerOnKillEvent (0.83) |
| movement | 81 | BNG.SmoothLocomotion.DoRigidBodyJump (0.83) |
| damage | 53 | BNG.Damageable.DealDamage(float) (0.99) |
| signal | 48 | AudioObject.afterPlayEvent (0.45) |
| status | 20 | TossedEquipment.Freeze (0.70) |

## Player candidates

- **PlayerHealthManager** (Assembly-CSharp.dll) score 0.82: hp fields ['health'], damage methods ['Damage', 'DamageFromPosition']
- **BNG.Damageable** (Assembly-CSharp.dll) score 0.7: hp fields ['Health'], damage methods ['DealDamage', 'DealDamage']
- **Enemy.DamageReceiverBlocker** (Assembly-CSharp.dll) score 0.65: hp fields ['health'], damage methods ['DamageBlocker']
- **Enemy.Enemy** (Assembly-CSharp.dll) score 0.63: hp fields ['health'], damage methods ['Damage', 'HasBeenDamaged', 'OnDamage']
- **Enemy.EnemyHelicopter** (Assembly-CSharp.dll) score 0.53: hp fields ['health'], damage methods ['Damage']

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `AreaOfEffectDamageCheck.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.Arrow.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.ArrowGrabArea.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.ArrowGrabArea.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.BulletInsert.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.Button.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.Button.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.CollisionSound.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.DamageCollider.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.DamageCollider.OnCollisionEvent` | impact | `public virtual void OnCollisionEvent(Collision collision)` |
| 0.99 | `BNG.Damageable.DealDamage(float)` | damage | `public virtual void DealDamage(float damageAmount)` |
| 0.99 | `BNG.Damageable.DealDamage(float,Nullable<Vector3>,Nullable<Vector3>,bool reactToHit =,GameObject,GameObject)` | damage | `public virtual void DealDamage(float damageAmount, Nullable<Vector3> hitPosition, Nullable<Vector3> hitNormal, bool reactToHit = True, GameObject sender, GameObject receiver)` |
| 0.99 | `BNG.GrabPointTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.GrabPointTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.Grabbable.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.Grabbable.OnCollisionExit` | impact | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `BNG.Grabbable.OnCollisionStay` | impact | `private void OnCollisionStay(Collision collision)` |
| 0.99 | `BNG.GrabbableHaptics.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.GrabbablesInTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.GrabbablesInTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.GrabberArea.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.GrabberArea.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.HandModelSwitcher.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.HandPhysics.OnCollisionStay` | impact | `private void OnCollisionStay(Collision collision)` |
| 0.99 | `BNG.HandleHelper.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.HeadCollisionFade.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision col)` |
| 0.99 | `BNG.HeadCollisionFade.OnCollisionExit` | impact | `private void OnCollisionExit(Collision col)` |
| 0.99 | `BNG.HeadCollisionMove.OnCollisionExit` | impact | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `BNG.HeadCollisionMove.OnCollisionStay` | impact | `private void OnCollisionStay(Collision collision)` |
| 0.99 | `BNG.MagazineEjector.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.MagazineSlide.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.MagazineSlide.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.Projectile.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.Projectile.OnCollisionEvent` | impact | `public virtual void OnCollisionEvent(Collision collision)` |
| 0.99 | `BNG.PunctureCollider.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.RemoteGrabber.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.RemoteGrabber.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.SmoothLocomotion.OnCollisionStay` | impact | `private void OnCollisionStay(Collision collisionInfo)` |
| 0.99 | `BNG.TeleportPlayerOnEnter.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.UIButtonCollider.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.UIButtonCollider.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.VehicleController.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EnemyLimbStumpGib.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EnemyWeaponToss.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EnvironmentalHazardDropHazardDropper.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EpicToonFX.ETFXTarget.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider col)` |
| 0.99 | `Equipment.EquipmentPickup.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `Equipment.PlacedEquipment.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EventTriggerBoxPlayer.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `EventTriggerBoxPlayer.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `F2VRBowlingRagdollPart.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `HornetSwarmAOEDetector.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `MaintainedPropulsedPlayerDamage.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `MaintainedPropulsedPlayerDamage.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerClimbing.PlayerClimbPointPerchActivator.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerClimbing.PlayerClimbPointPerchActivator.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `PlayerDropOnEnemyCollider.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerHidingSpotStealthBush.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerHidingSpotStealthBush.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `PlayerInteractionCone.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |

## combat (154)

| score | id | signature |
|---|---|---|
| 0.88 | `BNG.Projectile.DoRayCastProjectile` | `public virtual void DoRayCastProjectile()` |
| 0.86 | `BNG.ProjectileLauncher.ShootProjectile()` | `public void ShootProjectile()` |
| 0.81 | `BNG.ProjectileLauncher.ShootProjectile(float)` | `public GameObject ShootProjectile(float projectileForce)` |
| 0.80 | `PolygonArsenal.PolygonFireProjectile.ShootProjectile` | `private void ShootProjectile()` |
| 0.73 | `PlayerWeaponArmed.IncreaseKillsWithWeapon` | `public void IncreaseKillsWithWeapon(int amount)` |
| 0.73 | `BNG.Revolver.OnShoot` | `public void OnShoot()` |
| 0.73 | `PlayerMeleeArmed.OnMeleeHitVR` | `public void OnMeleeHitVR(VR_MeleeHitRegister vrHitRegister)` |
| 0.72 | `PlayerArmManager.PlaySoundBigSwing` | `public void PlaySoundBigSwing()` |
| 0.72 | `PlayerArmManager.PlaySoundSmallSwing` | `public void PlaySoundSmallSwing()` |
| 0.70 | `BNG.Arrow.ShootArrow` | `public void ShootArrow(Vector3 shotForce)` |
| 0.70 | `BNG.DemoScript.ShootLauncher` | `public void ShootLauncher()` |
| 0.70 | `LevelController.ReloadLevel` | `public void ReloadLevel()` |
| 0.70 | `SaveSystem.ReloadProgressFromFile` | `public void ReloadProgressFromFile()` |
| 0.69 | `BNG.BulletInsert.DoInternalWeaponInsert` | `public bool DoInternalWeaponInsert(Grabbable grab)` |
| 0.69 | `BNG.RaycastWeapon.OnAttachedAmmo()` | `public virtual void OnAttachedAmmo()` |
| 0.69 | `BNG.RaycastWeapon.OnAttachedAmmo(Magazine)` | `public virtual void OnAttachedAmmo(Magazine attachMagazine)` |
| 0.69 | `BNG.RaycastWeapon.OnDetachedAmmo` | `public virtual void OnDetachedAmmo()` |
| 0.69 | `BNG.RaycastWeapon.OnWeaponCharged` | `public virtual void OnWeaponCharged(bool allowCasingEject)` |
| 0.68 | `WeaponPickup.CreateFireProjectile` | `public Projectile CreateFireProjectile()` |
| 0.67 | `Enemy.EnemyHuman.DoAttack` | `private void DoAttack()` |
| 0.66 | `BNG.AmmoDispenser.GrabAmmo` | `public void GrabAmmo(Grabber grabber)` |
| 0.66 | `BNG.DemoScript.GrabAmmo` | `public void GrabAmmo(Grabber grabber)` |
| 0.66 | `BNG.Magazine.UpdateAllBulletGraphics` | `public virtual void UpdateAllBulletGraphics()` |
| 0.66 | `BNG.Projectile.MarkAsRaycastBullet` | `public virtual void MarkAsRaycastBullet()` |
| 0.66 | `EnemyWeaponToss.UnfreezeWeapon` | `public void UnfreezeWeapon()` |
| 0.66 | `EpicToonFX.ETFXSceneManager.LoadSceneSwordCombat` | `public void LoadSceneSwordCombat()` |
| 0.66 | `EpicToonFX.ETFXSceneManager.LoadSceneSwordCombat2` | `public void LoadSceneSwordCombat2()` |
| 0.66 | `HUDAmmoIndicator.RefreshOutOfAmmoCheck` | `public void RefreshOutOfAmmoCheck()` |
| 0.66 | `HUDAmmoIndicatorSlot.LowAmmo` | `public void LowAmmo()` |
| 0.66 | `HUDReticleRoot.ClearWeaponCrosshair` | `public void ClearWeaponCrosshair()` |
| 0.66 | `HUDReticleRoot.SpawnWeaponCrosshair` | `public void SpawnWeaponCrosshair(WeaponInformation weaponInfo)` |
| 0.66 | `PlayerArmManager.TossWeapon` | `public void TossWeapon(WeaponPickup weapon, ControllerHand hand)` |
| 0.66 | `PolygonArsenal.PolygonSceneSelect.CBLoadSceneSword` | `public void CBLoadSceneSword()` |
| 0.66 | `PolygonArsenal.PolygonSceneSelect.CBLoadSceneSwordTrail` | `public void CBLoadSceneSwordTrail()` |
| 0.65 | `BNG.RaycastWeapon.CheckReloadInput` | `public virtual void CheckReloadInput()` |
| 0.65 | `BNG.RaycastWeapon.Reload` | `public virtual void Reload()` |
| 0.65 | `BNG.RaycastWeapon.Shoot` | `public virtual void Shoot()` |
| 0.65 | `BNG.RaycastWeapon.onShootEvent` | (UnityEvent field) |
| 0.65 | `Enemy.EnemyHuman.MaintainAttackPosition` | `public void MaintainAttackPosition()` |
| 0.65 | `Enemy.EnemyHuman.StartAttackSequence` | `public void StartAttackSequence()` |
| 0.64 | `PolygonArsenal.PolygonBeamScript.ShootBeamInDir` | `private void ShootBeamInDir(Vector3 start, Vector3 dir)` |
| 0.62 | `EpicToonFX.ETFXSceneManager.LoadSceneFire` | `public void LoadSceneFire()` |
| 0.62 | `HUDAmmoIndicator.FireNextSlot` | `public void FireNextSlot()` |
| 0.62 | `PolygonArsenal.PolygonSceneSelect.ENVLoadSceneFire` | `public void ENVLoadSceneFire()` |
| 0.62 | `PolygonArsenal.PolygonSceneSelect.ENVLoadSceneFire2` | `public void ENVLoadSceneFire2()` |
| 0.61 | `AI.SquadAgent.IsEquippedWithWeapon` | `public bool IsEquippedWithWeapon()` |
| 0.61 | `LevelController.IsInLimitedAmmoMode` | `public bool IsInLimitedAmmoMode()` |
| 0.61 | `PlayerArmManager.IsUsingRangedWeapon` | `public bool IsUsingRangedWeapon(ControllerHand hand)` |
| 0.61 | `PlayerArmManager.IsWeaponEquippedInAnyHand` | `public bool IsWeaponEquippedInAnyHand()` |
| 0.61 | `BNG.RaycastWeapon.onAttachedAmmoEvent` | (UnityEvent field) |
| 0.61 | `BNG.RaycastWeapon.onDetachedAmmoEvent` | (UnityEvent field) |
| 0.61 | `BNG.RaycastWeapon.onWeaponChargedEvent` | (UnityEvent field) |
| 0.61 | `Enemy.EnemyHuman.AttemptSourceWeaponInEnvironment` | `public void AttemptSourceWeaponInEnvironment()` |
| 0.61 | `Enemy.EnemyHuman.DropEquippedWeapon` | `public void DropEquippedWeapon()` |
| 0.61 | `PlayerWeaponArmed.CheckWeaponBreak` | `public void CheckWeaponBreak()` |
| 0.61 | `WeaponPickup.BreakWeapon` | `public void BreakWeapon()` |
| 0.60 | `AimAssist.PlayerAimAssistManager.UpdateAutoAimAnchor` | `public void UpdateAutoAimAnchor(bool newEnemy)` |
| 0.60 | `HUDAmmoIndicator.RefreshLowAmmoWarning` | `private void RefreshLowAmmoWarning()` |
| 0.60 | `PlayerArmManager.CheckHandSwapWeapon` | `private void CheckHandSwapWeapon()` |
| 0.60 | `PlayerArmManager.ToggleSecondaryWeapon` | `private void ToggleSecondaryWeapon(ControllerHand hand)` |
| ... | 94 more | |

## damage (53)

| score | id | signature |
|---|---|---|
| 0.99 | `BNG.Damageable.DealDamage(float)` | `public virtual void DealDamage(float damageAmount)` |
| 0.99 | `BNG.Damageable.DealDamage(float,Nullable<Vector3>,Nullable<Vector3>,bool reactToHit =,GameObject,GameObject)` | `public virtual void DealDamage(float damageAmount, Nullable<Vector3> hitPosition, Nullable<Vector3> hitNormal, bool reactToHit = True, GameObject sender, GameObject receiver)` |
| 0.92 | `Enemy.DamageReceiver.Damage` | `public void Damage(float amount, Vector3 hitNormal, bool weakSpotEligible, CharacterOrigin origin, float force = 60, ProjectileInformation projectileInformation, float gibVelocityMultiplier = 0)` |
| 0.92 | `Enemy.DamageReceiverBlocker.DamageBlocker` | `public void DamageBlocker(float amount)` |
| 0.92 | `Enemy.Enemy.Damage` | `public virtual void Damage(float damageAmount)` |
| 0.92 | `Enemy.EnemyHelicopter.Damage` | `public void Damage(float amount)` |
| 0.92 | `HUDDamageIndicator.IncreaseDamage` | `public void IncreaseDamage(float damageAmount, bool armored)` |
| 0.92 | `HUDDamageIndicatorRoot.DisplayDamage` | `public void DisplayDamage(float damageAmount, Transform origin, bool armored)` |
| 0.92 | `PlayerHealthManager.Damage` | `public void Damage(float amount, bool includeArmor = True, HapticEvent hapticEvent = 0, Transform hitOrigin)` |
| 0.92 | `PlayerHealthManager.DamageFromPosition` | `public void DamageFromPosition(float amount, Transform originTransform, HapticEvent hapticEvent = 0)` |
| 0.88 | `Enemy.Enemy.OnDamage` | `public virtual void OnDamage()` |
| 0.87 | `Enemy.EnemyHuman.Damage` | `public override void Damage(float damageAmount)` |
| 0.87 | `Enemy.TrainingTargetEnemy.Damage` | `public override void Damage(float damageAmount)` |
| 0.87 | `EnvironmentalHazardExplosive.Damage` | `public override void Damage(float damageAmount)` |
| 0.86 | `BNG.Projectile.DoHitFX` | `public virtual void DoHitFX(Vector3 pos, Quaternion rot, Collider col)` |
| 0.83 | `Enemy.EnemyHuman.OnDamage` | `public override void OnDamage()` |
| 0.80 | `EnemyHelicopterDamageReceiver.Damage` | `public void Damage()` |
| 0.80 | `HUDHealthHeartbeatMonitor.DamageFlash` | `public void DamageFlash()` |
| 0.75 | `AssistManager.DamageReductionAssistActive` | `public bool DamageReductionAssistActive()` |
| 0.75 | `Enemy.DamageReceiver.IsDamageBeingBlocked` | `public bool IsDamageBeingBlocked()` |
| 0.75 | `PolygonArsenal.PolygonSceneSelect.CBLoadSceneSurfaceDmg` | `public void CBLoadSceneSurfaceDmg()` |
| 0.75 | `BNG.Projectile.onDealtDamageEvent` | (UnityEvent field) |
| 0.75 | `Enemy.DamageReceiver.onDamageReceived` | (UnityEvent field) |
| 0.74 | `PlayerMovement.FallDamageCheck` | `private void FallDamageCheck()` |
| 0.74 | `BNG.VRKeyboardKey.OnKeyHit()` | `public virtual void OnKeyHit()` |
| 0.74 | `BNG.VRKeyboardKey.OnKeyHit(string)` | `public virtual void OnKeyHit(string key)` |
| 0.73 | `RootMotion.FinalIK.HitReaction.Hit` | `public void Hit(Collider collider, Vector3 force, Vector3 point)` |
| 0.73 | `RootMotion.FinalIK.HitReactionVRIK.Hit` | `public void Hit(Collider collider, Vector3 force, Vector3 point)` |
| 0.72 | `BNG.RemoteGrabber.ObjectHit` | `private void ObjectHit(Collider colliderHit)` |
| 0.70 | `Projectiles.ProjectileInformation.DoesWeakSpotDamage` | `public bool DoesWeakSpotDamage()` |
| 0.69 | `BNG.RaycastWeapon.OnRaycastHit` | `public virtual void OnRaycastHit(RaycastHit hit)` |
| 0.66 | `Enemy.DamageReceiver.HitWithToss` | `public void HitWithToss()` |
| 0.66 | `Equipment.PlacedEquipment.HitByPlayer` | `public virtual void HitByPlayer()` |
| 0.66 | `HUDHitIndicator.HitIndicator` | `public void HitIndicator(bool weakPoint, bool armor, Vector3 worldPosition)` |
| 0.66 | `PlayerInteractable.ResetHasHitGround` | `public void ResetHasHitGround()` |
| 0.64 | `Projectiles.DamageDealingProjectile.AttemptToDamage` | `protected virtual bool AttemptToDamage(Transform hit, Transform worldOrigin, Vector3 hitPos, PlayerWeaponArmed playerWeapon)` |
| 0.64 | `Projectiles.SpherecastProjectile.TryDamageReceiver` | `private bool TryDamageReceiver(DamageReceiver damageReceiver)` |
| 0.64 | `VR_MeleeHitRegister.TryDamageReceiver` | `private bool TryDamageReceiver(DamageReceiver damageReceiver)` |
| 0.61 | `Enemy.Enemy.DisplayHitIndicator` | `public virtual bool DisplayHitIndicator()` |
| 0.61 | `Enemy.DamageReceiver.onHitWithToss` | (UnityEvent field) |
| 0.61 | `Equipment.PlacedBearTrap.HitByPlayer` | `public override void HitByPlayer()` |
| 0.61 | `Equipment.PlacedClaymore.HitByPlayer` | `public override void HitByPlayer()` |
| 0.61 | `HitReaction.HitPoint.Hit` | `public virtual void Hit(Vector3 force, Vector3 point)` |
| 0.61 | `HitReaction.HitPointBone.Hit` | `public override void Hit(Vector3 force, Vector3 point)` |
| 0.61 | `HitReactionVRIK.Offset.Hit` | `public virtual void Hit(Vector3 force, AnimationCurve[] curves, Vector3 point)` |
| 0.61 | `HitReactionVRIK.RotationOffset.Hit` | `public override void Hit(Vector3 force, AnimationCurve[] curves, Vector3 point)` |
| 0.60 | `HUDHitIndicator.PlaceOnLastHit` | `private void PlaceOnLastHit()` |
| 0.60 | `PlayerStompCollider.TrySendHitSignal` | `private void TrySendHitSignal()` |
| 0.56 | `EnvironmentalHazard.DisplayHitIndicator` | `public override bool DisplayHitIndicator()` |
| 0.56 | `Snowman.DisplayHitIndicator` | `public override bool DisplayHitIndicator()` |
| 0.55 | `BNG.Explosive.dealDelayedDamaged` | `private IEnumerator dealDelayedDamaged(Damageable damageable, float delayTime)` |
| 0.45 | `UnityEngine.XR.Interaction.Toolkit.XRInteractorLineVisual.ExtractHitInformation` | `private bool ExtractHitInformation(ref NativeArray<Vector3> targetPoints, int numTargetPoints, out Vector3 targetEndPoint, out bool hitSnapVolume)` |
| 0.45 | `UnityEngine.XR.Interaction.Toolkit.XRRayInteractor.CacheRaycastHit` | `private void CacheRaycastHit()` |

## death (106)

| score | id | signature |
|---|---|---|
| 0.83 | `Enemy.EnemySpawner.TriggerOnKillEvent` | `public void TriggerOnKillEvent()` |
| 0.80 | `EnemyRadioManager.QueueDeathMessage` | `public void QueueDeathMessage(EnemyHuman enemy)` |
| 0.80 | `PolygonArsenal.PolygonSceneSelect.CBLoadSceneDeath` | `public void CBLoadSceneDeath()` |
| 0.77 | `EnemyRadioManager.PlayKillConfirm` | `private void PlayKillConfirm()` |
| 0.75 | `Enemy.Enemy.Kill` | `public virtual void Kill()` |
| 0.75 | `Enemy.LevelThreatController.TryDelayTimerWithKill` | `public void TryDelayTimerWithKill(LevelCombatTimerIncreaseInformation increaseInformation)` |
| 0.75 | `HUDKillConfirmationRoot.KillConfirm` | `public void KillConfirm(Transform worldTarget)` |
| 0.75 | `LevelController.IncreaseKillCount` | `public void IncreaseKillCount()` |
| 0.72 | `BNG.InputBridge.ApplyDeadZones` | `private Vector2 ApplyDeadZones(Vector2 pos, float deadZoneX, float deadZoneY)` |
| 0.70 | `Enemy.EnemyHuman.BackbreakerKill` | `public void BackbreakerKill(Vector3 direction, bool doIncrease = True)` |
| 0.70 | `Enemy.EnemyHuman.Kill` | `public override void Kill()` |
| 0.70 | `Enemy.TrainingTargetEnemy.Kill` | `public override void Kill()` |
| 0.70 | `EnvironmentalHazardDestructible.Kill` | `public override void Kill()` |
| 0.70 | `EnvironmentalHazardDropHazard.Kill` | `public override void Kill()` |
| 0.70 | `EnvironmentalHazardExplosive.Kill` | `public override void Kill()` |
| 0.70 | `HazardLaserWire.Kill` | `public override void Kill()` |
| 0.70 | `Objectives.LevelObjectiveSurviveWaves.RefreshKillCount` | `public void RefreshKillCount()` |
| 0.70 | `Objectives.LevelObjectiveSurviveWaves.RefreshTotalEnemiesToKill` | `public void RefreshTotalEnemiesToKill()` |
| 0.70 | `PlayerHealthManager.IsDead` | `public bool IsDead()` |
| 0.70 | `Snowman.Kill` | `public override void Kill()` |
| 0.70 | `Enemy.Enemy.onKill` | (UnityEvent field) |
| 0.70 | `Enemy.EnemySpawner.onKill` | (UnityEvent field) |
| 0.69 | `Enemy.Enemy.KillConfirm` | `protected virtual void KillConfirm()` |
| 0.69 | `EnemyRadioManager.ResetKillConfirmCountdown` | `private void ResetKillConfirmCountdown()` |
| 0.64 | `EnvironmentalHazard.KillConfirm` | `protected override void KillConfirm()` |
| 0.64 | `Objectives.EnemyWaveBlueprint.AreEnoughEnemiesDead` | `private bool AreEnoughEnemiesDead()` |
| 0.64 | `Snowman.KillConfirm` | `protected override void KillConfirm()` |
| 0.62 | `PlayerLook.ApplyRadialDeadzone` | `private Vector2 ApplyRadialDeadzone(Vector2 input, float deadzone)` |
| 0.62 | `AI.PlayerTrailPoint.Destroy` | `public void Destroy()` |
| 0.62 | `BNG.Damageable.DestroyThis` | `public virtual void DestroyThis()` |
| 0.62 | `BNG.Grabbable.DestroyRigidbody` | `public virtual void DestroyRigidbody()` |
| 0.62 | `Enemy.EnemyHumanRagdollManager.CheckIfDestroyPhysics` | `public void CheckIfDestroyPhysics()` |
| 0.62 | `Equipment.PlacedEquipment.DestroyRigidbody` | `public void DestroyRigidbody()` |
| 0.62 | `FleeceVisualNovelExample.DestroyAllChildren` | `public void DestroyAllChildren(Transform t)` |
| 0.62 | `HUDGPS.DestroyIcon` | `public void DestroyIcon(HUDGPSIcon icon)` |
| 0.62 | `PlayerImmobilizer.DestroyAllImmobilizers` | `public void DestroyAllImmobilizers()` |
| 0.62 | `TimeManager.DestroyAllTimescales` | `public void DestroyAllTimescales()` |
| 0.62 | `TimeManager.DestroyTimeScale` | `public void DestroyTimeScale(TimeScale timeScale)` |
| 0.62 | `TossedEquipment.DestroyCollider` | `public void DestroyCollider()` |
| 0.60 | `System.Diagnostics.Process.Kill` | `public void Kill()` |
| 0.57 | `HUDGPSIcon.CheckDestroy` | `public virtual bool CheckDestroy()` |
| 0.57 | `Enemy.EnemyHuman.DestroyMarker` | `public void DestroyMarker()` |
| 0.57 | `HighlightManager.MaterialHighlight.DestroyMaterials` | `public void DestroyMaterials()` |
| 0.57 | `MusicObject.FadeOutAndDestroy` | `public void FadeOutAndDestroy()` |
| 0.57 | `TouchWalls.EffectorLink.Destroy` | `public void Destroy(InteractionSystem interactionSystem)` |
| 0.56 | `BNG.BulletHole.DestroySelf` | `private void DestroySelf()` |
| 0.56 | `Enemy.EnemyHumanRagdollManager.DestroyPhysics` | `private void DestroyPhysics()` |
| 0.56 | `IAmYourBeastNeedleDrop.DestroyAndPlay` | `private void DestroyAndPlay()` |
| 0.56 | `MeshCombiner.CheckDestroyCombinedChildren` | `private void CheckDestroyCombinedChildren()` |
| 0.56 | `PolygonArsenal.PolygonProjectileScript.DestroyMissile` | `private void DestroyMissile()` |
| 0.56 | `WeaponBreakParent.DestroyObject` | `private void DestroyObject()` |
| 0.55 | `UnityEngine.Rendering.Universal.LibTessDotNet.MeshUtils.KillEdge` | `public static void KillEdge(MeshUtils.Edge eDel)` |
| 0.55 | `UnityEngine.Rendering.Universal.LibTessDotNet.MeshUtils.KillFace` | `public static void KillFace(MeshUtils.Face fDel, MeshUtils.Face newLFace)` |
| 0.55 | `UnityEngine.Rendering.Universal.LibTessDotNet.MeshUtils.KillVertex` | `public static void KillVertex(MeshUtils.Vertex vDel, MeshUtils.Vertex newOrg)` |
| 0.55 | `UnityEngine.Playables.PlayableBehaviour.OnPlayableDestroy` | `public virtual void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.ActivationControlPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.ActivationMixerPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.BasicPlayableBehaviour.OnPlayableDestroy` | `public virtual void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.DirectorControlPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| 0.55 | `UnityEngine.Timeline.PrefabControlPlayable.OnPlayableDestroy` | `public override void OnPlayableDestroy(Playable playable)` |
| ... | 46 more | |

## impact (354)

| score | id | signature |
|---|---|---|
| 0.99 | `AreaOfEffectDamageCheck.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.Arrow.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.ArrowGrabArea.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.ArrowGrabArea.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.BulletInsert.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.Button.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.Button.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.CollisionSound.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.DamageCollider.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.DamageCollider.OnCollisionEvent` | `public virtual void OnCollisionEvent(Collision collision)` |
| 0.99 | `BNG.GrabPointTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.GrabPointTrigger.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.Grabbable.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.Grabbable.OnCollisionExit` | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `BNG.Grabbable.OnCollisionStay` | `private void OnCollisionStay(Collision collision)` |
| 0.99 | `BNG.GrabbableHaptics.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.GrabbablesInTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.GrabbablesInTrigger.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.GrabberArea.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.GrabberArea.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.HandModelSwitcher.OnTriggerEnter` | `public void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.HandPhysics.OnCollisionStay` | `private void OnCollisionStay(Collision collision)` |
| 0.99 | `BNG.HandleHelper.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.HeadCollisionFade.OnCollisionEnter` | `private void OnCollisionEnter(Collision col)` |
| 0.99 | `BNG.HeadCollisionFade.OnCollisionExit` | `private void OnCollisionExit(Collision col)` |
| 0.99 | `BNG.HeadCollisionMove.OnCollisionExit` | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `BNG.HeadCollisionMove.OnCollisionStay` | `private void OnCollisionStay(Collision collision)` |
| 0.99 | `BNG.MagazineEjector.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.MagazineSlide.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.MagazineSlide.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.Projectile.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.Projectile.OnCollisionEvent` | `public virtual void OnCollisionEvent(Collision collision)` |
| 0.99 | `BNG.PunctureCollider.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `BNG.RemoteGrabber.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.RemoteGrabber.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.SmoothLocomotion.OnCollisionStay` | `private void OnCollisionStay(Collision collisionInfo)` |
| 0.99 | `BNG.TeleportPlayerOnEnter.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.UIButtonCollider.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `BNG.UIButtonCollider.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `BNG.VehicleController.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EnemyLimbStumpGib.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EnemyWeaponToss.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EnvironmentalHazardDropHazardDropper.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EpicToonFX.ETFXTarget.OnTriggerEnter` | `private void OnTriggerEnter(Collider col)` |
| 0.99 | `Equipment.EquipmentPickup.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `Equipment.PlacedEquipment.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `EventTriggerBoxPlayer.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `EventTriggerBoxPlayer.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `F2VRBowlingRagdollPart.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `HornetSwarmAOEDetector.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `MaintainedPropulsedPlayerDamage.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `MaintainedPropulsedPlayerDamage.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerClimbing.PlayerClimbPointPerchActivator.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerClimbing.PlayerClimbPointPerchActivator.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `PlayerDropOnEnemyCollider.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerHidingSpotStealthBush.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerHidingSpotStealthBush.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `PlayerInteractionCone.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `PlayerInteractionCone.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `PlayerPrioritisedInteractableDetector.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| ... | 294 more | |

## item (152)

| score | id | signature |
|---|---|---|
| 0.95 | `Enemy.EnemyHuman.EquipWeaponPickup` | `public void EquipWeaponPickup(WeaponPickup pickup)` |
| 0.94 | `Enemy.EnemyHuman.WeaponPickupIsValidForPickup` | `private bool WeaponPickupIsValidForPickup(WeaponPickup pickup)` |
| 0.88 | `TutorialCombatManager.TriggerPickupTutorial` | `public void TriggerPickupTutorial()` |
| 0.78 | `PlayerLookBob.TriggerEquipBob` | `public void TriggerEquipBob(Vector3 pickupPosition)` |
| 0.75 | `BNG.Grabbable.DropItem(Grabber)` | `public virtual void DropItem(Grabber droppedBy)` |
| 0.75 | `BNG.Grabbable.DropItem(Grabber,bool,bool)` | `public virtual void DropItem(Grabber droppedBy, bool resetVelocity, bool resetParent)` |
| 0.75 | `BNG.Grabbable.DropItem(bool,bool)` | `public virtual void DropItem(bool resetVelocity, bool resetParent)` |
| 0.75 | `PolygonArsenal.PolygonSceneSelect.INTLoadSceneHeal` | `public void INTLoadSceneHeal()` |
| 0.74 | `PlayerArmManager.DroppedEquippedPickup` | `private void DroppedEquippedPickup(WeaponPickup pickup, ControllerHand hand, bool equimentHasAmmo)` |
| 0.74 | `PlayerArmManager.LerpPickupToHand` | `private void LerpPickupToHand(ControllerHand hand)` |
| 0.73 | `BNG.HandController.OnGrabDrop` | `public virtual void OnGrabDrop()` |
| 0.73 | `PlayerWeaponArmed.FinishEquip` | `public void FinishEquip()` |
| 0.73 | `TutorialCombatManager.TriggerDropTutorial` | `public void TriggerDropTutorial()` |
| 0.70 | `BNG.Climbable.DropItem` | `public override void DropItem(Grabber droppedBy)` |
| 0.70 | `InputCheck.ConsumeForThisFrame` | `public void ConsumeForThisFrame()` |
| 0.70 | `InputManager.ConsumeAllInputsForFrame` | `public void ConsumeAllInputsForFrame()` |
| 0.70 | `PlayerArmManager.EquipSecondary` | `public void EquipSecondary(GameObject prefab, ControllerHand hand)` |
| 0.70 | `PlayerArmManager.EquipWeapon` | `public void EquipWeapon(WeaponPickup pickup, ControllerHand hand, EquipmentPickup equipmentPickup)` |
| 0.70 | `PlayerArmManager.HealAnimation` | `public bool HealAnimation(PlayerHealthPickup pickup, ControllerHand hand)` |
| 0.70 | `PlayerSecondaryArm.Equip` | `public virtual void Equip()` |
| 0.70 | `PolygonArsenal.PolygonSceneSelect.INTLoadSceneLoot` | `public void INTLoadSceneLoot()` |
| 0.70 | `Steamworks.NativeMethods.ISteamInventory_ConsumeItem` | `public static extern bool ISteamInventory_ConsumeItem(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.70 | `Steamworks.NativeMethods.ISteamInventory_SendItemDropHeartbeat` | `public static extern void ISteamInventory_SendItemDropHeartbeat(IntPtr instancePtr)` |
| 0.69 | `Enemy.EnemyHuman.FindNearestWeaponPickup` | `private void FindNearestWeaponPickup()` |
| 0.67 | `RootMotion.Demos.PickUp2Handed.OnDrop` | `private void OnDrop(FullBodyBipedEffector effectorType, InteractionObject interactionObject)` |
| 0.65 | `BNG.Grabber.DidDrop` | `public virtual void DidDrop()` |
| 0.65 | `EnvironmentalHazardDropHazardDropper.Drop` | `public void Drop()` |
| 0.65 | `F2VRCheatManager.ConsumeLevelSelectRefresh` | `public bool ConsumeLevelSelectRefresh()` |
| 0.65 | `PlayerSecondaryArmHealing.Equip` | `public override void Equip()` |
| 0.65 | `Progress.ProgressManager.UpgradeGradesFromBestTimes` | `public void UpgradeGradesFromBestTimes()` |
| 0.65 | `RocketLauncherPickup.ConsumeUse` | `public override void ConsumeUse()` |
| 0.65 | `WeaponPickup.ConsumeUse` | `public virtual void ConsumeUse()` |
| 0.65 | `WeaponPickup.EnemyEquip` | `public void EnemyEquip(Transform holdAnchor)` |
| 0.65 | `WeaponPickup.onEnemyEquip` | (UnityEvent field) |
| 0.65 | `Steamworks.NativeMethods.ISteamInventory_TriggerItemDrop` | `public static extern bool ISteamInventory_TriggerItemDrop(IntPtr instancePtr, out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.64 | `Enemy.EnemyHuman.WeaponPickupIsValidForSearch` | `private bool WeaponPickupIsValidForSearch(WeaponPickup pickup)` |
| 0.64 | `PlayerArmManager.CheckEquipSecondary` | `private void CheckEquipSecondary(ControllerHand hand)` |
| 0.64 | `PlayerArmManager.TryEquipSecondary` | `private void TryEquipSecondary(ControllerHand hand)` |
| 0.63 | `UnityEngine.EventSystems.EventTrigger.OnDrop` | `public virtual void OnDrop(PointerEventData eventData)` |
| 0.60 | `BNG.Grabbable.GrabItem` | `public virtual void GrabItem(Grabber grabbedBy)` |
| 0.60 | `BNG.Grabbable.GrabRemoteItem` | `public virtual void GrabRemoteItem(Grabber grabbedBy)` |
| 0.60 | `FleeceShopExample.QueueItem` | `public void QueueItem(string itemName)` |
| 0.60 | `PlayerArmSet.CanDrop` | `public virtual bool CanDrop()` |
| 0.60 | `EnvironmentalHazardDropHazard.Drop` | `public void Drop()` |
| 0.60 | `PlayerWeaponArmed.EquipHasFinished` | `public bool EquipHasFinished()` |
| 0.59 | `Enemy.EnemyHuman.SpawnAndEquipFallbackWeapon` | `private void SpawnAndEquipFallbackWeapon()` |
| 0.59 | `Enemy.EnemyHuman.SpawnAndEquipStartingWeapon` | `private void SpawnAndEquipStartingWeapon()` |
| 0.59 | `PlayerArmManager.CheckDropPrimary` | `private void CheckDropPrimary(ControllerHand hand)` |
| 0.58 | `BNG.SampleHandController.DoHeldItemPose` | `public virtual void DoHeldItemPose()` |
| 0.58 | `Steamworks.SteamGameServerInventory.TriggerItemDrop` | `public static bool TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.58 | `Steamworks.SteamInventory.TriggerItemDrop` | `public static bool TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.58 | `Unity.VisualScripting.UnityMessageListener.OnDrop` | `public void OnDrop(PointerEventData eventData)` |
| 0.58 | `Unity.VisualScripting.UnityOnDropMessageListener.OnDrop` | `public void OnDrop(PointerEventData eventData)` |
| 0.58 | `UnityEngine.UIElements.ListViewReorderableDragAndDropController.OnDrop` | `public override void OnDrop(IListDragAndDropArgs args)` |
| 0.58 | `UnityEngine.UIElements.TreeViewReorderableDragAndDropController.OnDrop` | `public override void OnDrop(IListDragAndDropArgs args)` |
| 0.55 | `BNG.Climbable.GrabItem` | `public override void GrabItem(Grabber grabbedBy)` |
| 0.55 | `BNG.GrabbableBezierLine.HighlightItem` | `public void HighlightItem(Grabber touchingGrabber)` |
| 0.55 | `BNG.GrabbableBezierLine.UnhighlightItem` | `public void UnhighlightItem()` |
| 0.55 | `BNG.GrabbableHighlight.HighlightItem` | `public void HighlightItem()` |
| 0.55 | `BNG.GrabbableHighlight.UnhighlightItem` | `public void UnhighlightItem()` |
| ... | 92 more | |

## movement (81)

| score | id | signature |
|---|---|---|
| 0.83 | `BNG.SmoothLocomotion.DoRigidBodyJump` | `public virtual void DoRigidBodyJump()` |
| 0.83 | `PlayerArmBobbing.TriggerJumpBob` | `public void TriggerJumpBob()` |
| 0.83 | `PlayerMovement.PlayFootstep` | `public void PlayFootstep()` |
| 0.78 | `BNG.PlayerTeleport.DoCheckTeleport` | `public void DoCheckTeleport()` |
| 0.78 | `PlayerMovement.EndSprint` | `public void EndSprint()` |
| 0.75 | `PlayerArmSet.Jump` | `public virtual void Jump()` |
| 0.73 | `PlayerArmBobbing.TriggerSkidBob` | `public void TriggerSkidBob()` |
| 0.73 | `PlayerMovement.EndSkid` | `public void EndSkid(bool resetWindUp = True)` |
| 0.73 | `PlayerMovement.FinishClimbToSurface` | `public void FinishClimbToSurface(PlayerClimbPointSurface surface, bool crouch)` |
| 0.70 | `BNG.LocomotionManager.UpdateTeleportStatus` | `public void UpdateTeleportStatus()` |
| 0.70 | `BNG.PlayerTeleport.AfterTeleport` | `public virtual void AfterTeleport()` |
| 0.70 | `BNG.PlayerTeleport.AfterTeleportFade` | `public virtual void AfterTeleportFade()` |
| 0.70 | `BNG.PlayerTeleport.BeforeTeleport` | `public virtual void BeforeTeleport()` |
| 0.70 | `BNG.PlayerTeleport.BeforeTeleportFade` | `public virtual void BeforeTeleportFade()` |
| 0.70 | `BNG.PlayerTeleport.TeleportPlayer` | `public void TeleportPlayer(Vector3 destination, Quaternion rotation)` |
| 0.70 | `BNG.PlayerTeleport.TeleportPlayerToTransform` | `public void TeleportPlayerToTransform(Transform destination)` |
| 0.70 | `BNG.PlayerTeleport.TryOrHideTeleport` | `public void TryOrHideTeleport()` |
| 0.70 | `BNG.SmoothLocomotion.CheckJump` | `public virtual bool CheckJump()` |
| 0.70 | `F2VRCheatManager.DoubleJumpHeightCheatActive` | `public bool DoubleJumpHeightCheatActive()` |
| 0.70 | `PlayerArmsEmpty.Jump` | `public override void Jump()` |
| 0.70 | `PlayerMovement.CanJump` | `public bool CanJump()` |
| 0.70 | `PlayerMovement.Teleport` | `public void Teleport(Vector3 position)` |
| 0.70 | `PlayerSecondaryArmSprinting.Jump` | `public void Jump()` |
| 0.70 | `PlayerWeaponArmed.Jump` | `public override void Jump()` |
| 0.70 | `IKSolverVR.Locomotion.onLeftFootstep` | (UnityEvent field) |
| 0.70 | `IKSolverVR.Locomotion.onRightFootstep` | (UnityEvent field) |
| 0.69 | `PlayerMovement.Jump` | `private void Jump()` |
| 0.69 | `PlayerMovement.UpdateJumpCheck` | `private void UpdateJumpCheck()` |
| 0.67 | `BNG.PlayerTeleport.doTeleport` | `private IEnumerator doTeleport(Vector3 playerDestination, Quaternion playerRotation, bool rotatePlayer)` |
| 0.65 | `BNG.PlayerTeleport.KeyDownForTeleport` | `public virtual bool KeyDownForTeleport()` |
| 0.65 | `BNG.PlayerTeleport.KeyUpFromTeleport` | `public virtual bool KeyUpFromTeleport()` |
| 0.65 | `BNG.SmoothLocomotion.CheckSprint` | `public virtual bool CheckSprint()` |
| 0.65 | `InputManager.ShouldAutoSprint` | `public bool ShouldAutoSprint()` |
| 0.65 | `PlayerMovement.Crouch` | `public void Crouch()` |
| 0.65 | `PlayerMovement.IsInFullSprint` | `public bool IsInFullSprint()` |
| 0.65 | `PlayerMovement.StartClimb` | `public void StartClimb(PlayerClimbPointJoint startPoint)` |
| 0.64 | `BNG.LocomotionManager.toggleTeleport` | `private void toggleTeleport(bool enabled)` |
| 0.64 | `BNG.PlayerTeleport.hideTeleport` | `protected virtual void hideTeleport()` |
| 0.64 | `BNG.PlayerTeleport.tryTeleport` | `protected virtual void tryTeleport()` |
| 0.64 | `BNG.PlayerTeleport.updateTeleport` | `protected virtual void updateTeleport()` |
| 0.64 | `PlayerMovement.StopFuryDash` | `private void StopFuryDash()` |
| 0.64 | `PlayerMovement.UpdateFuryDashStuckCheck` | `private void UpdateFuryDashStuckCheck()` |
| 0.60 | `InputManager.UsesToggleCrouch` | `public bool UsesToggleCrouch()` |
| 0.60 | `PlayerClimbRoot.PerformClimbCheck` | `public bool PerformClimbCheck()` |
| 0.59 | `BNG.PlayerTeleport.teleportClear` | `protected virtual bool teleportClear()` |
| 0.59 | `PlayerMovement.CanSprint` | `private bool CanSprint()` |
| 0.59 | `PlayerMovement.StartSkid` | `private void StartSkid()` |
| 0.59 | `PlayerMovement.ToggleCrouch` | `private void ToggleCrouch()` |
| 0.59 | `PlayerMovement.UpdateCrouchOffset` | `private void UpdateCrouchOffset(bool instant = False)` |
| 0.59 | `RootMotion.Demos.CharacterThirdPerson.Jump` | `protected virtual bool Jump()` |
| 0.59 | `RootMotion.Demos.CharacterThirdPerson.JumpSmooth` | `private IEnumerator JumpSmooth(Vector3 jumpVelocity)` |
| 0.58 | `UnityEngine.XR.Interaction.Toolkit.ClimbProvider.FinishClimbGrab` | `public void FinishClimbGrab(IXRSelectInteractor interactor)` |
| 0.57 | `IKSolverVR.Footstep.StepTo` | `public void StepTo(Vector3 p, Quaternion rootRotation, float stepThreshold)` |
| 0.56 | `UnityEngine.XR.Interaction.Toolkit.ClimbProvider.StepClimbMovement` | `private void StepClimbMovement(ClimbInteractable currentClimbInteractable, IXRSelectInteractor currentInteractor)` |
| 0.55 | `UnityEngine.XR.Interaction.Toolkit.TeleportationAnchor.RequestTeleport` | `public void RequestTeleport()` |
| 0.54 | `PlayerMovement.UpdateCrouchOffsetOnStart` | `private IEnumerator UpdateCrouchOffsetOnStart()` |
| 0.54 | `System.Linq.Expressions.Interpreter.LabelInfo.ValidateJump` | `private void ValidateJump(LabelScopeInfo reference)` |
| 0.52 | `UnityEngine.XR.Interaction.Toolkit.Locomotion.Climbing.ClimbTeleportInteractor.OnClimbAnchorUpdated` | `private void OnClimbAnchorUpdated(ClimbProvider provider)` |
| 0.52 | `UnityEngine.XR.Interaction.Toolkit.Locomotion.Climbing.ClimbTeleportInteractor.OnClimbBegin` | `private void OnClimbBegin(LocomotionSystem locomotionSystem)` |
| 0.52 | `UnityEngine.XR.Interaction.Toolkit.Locomotion.Climbing.ClimbTeleportInteractor.OnClimbEnd` | `private void OnClimbEnd(LocomotionSystem locomotionSystem)` |
| ... | 21 more | |

## progression (243)

| score | id | signature |
|---|---|---|
| 0.85 | `LevelController.CompleteLevel` | `public void CompleteLevel()` |
| 0.82 | `Objectives.LevelObjectiveFactorBased.CompleteFactorObjective` | `private void CompleteFactorObjective()` |
| 0.80 | `Objectives.LevelObjective.IsObjectiveComplete` | `public virtual bool IsObjectiveComplete()` |
| 0.80 | `Objectives.LevelObjective.onObjectiveCompleteEvent` | (UnityEvent field) |
| 0.78 | `Objectives.EnemyWaveBlueprint.BeginWave` | `public void BeginWave(LevelObjectiveSurviveWaves root, bool resetLoop = False)` |
| 0.77 | `HUDTimerIncrease.CreateScoreListing` | `public void CreateScoreListing(int amount, string description, int count, Texture iconTexture, Vector3 position)` |
| 0.77 | `HUDTimerIncreaseListing.InitializeScore` | `public void InitializeScore(int score, string description, int count, Texture iconTexture)` |
| 0.77 | `LevelHordeManager.IncreaseScore` | `public void IncreaseScore(int amount)` |
| 0.77 | `UILevelCompleteScreen.DisplayLevelNameComplete` | `public void DisplayLevelNameComplete()` |
| 0.75 | `BNG.BNGPlayerController.CheckPlayerElevationRespawn` | `public virtual void CheckPlayerElevationRespawn()` |
| 0.75 | `Objectives.LevelObjectiveDestroyHelicopter.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveDestroyObjects.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveFactorBased.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveInteractWithObjects.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveKillAllEnemies.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveKillEnemyWave.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveKillSelectedEnemies.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveReachHatch.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `Objectives.LevelObjectiveSurviveWaves.IsObjectiveComplete` | `public override bool IsObjectiveComplete()` |
| 0.75 | `StrangeScaffold.SWOTS.Platform.Achievements.AchievementStuff.UnlockAchievement` | `public static void UnlockAchievement(AchievementStuff.AchievementData ad)` |
| 0.73 | `EnemyHumanAnimationReceiver.CompleteKnockdownRecovery` | `public void CompleteKnockdownRecovery()` |
| 0.73 | `EnemyHumanAnimationReceiver.CompleteRecoil` | `public void CompleteRecoil()` |
| 0.73 | `HUDObjectiveListing.CompleteListing` | `public void CompleteListing()` |
| 0.73 | `Objectives.LevelObjectiveKillEnemyWave.TriggerWaveStart` | `public void TriggerWaveStart()` |
| 0.73 | `Objectives.LevelObjectiveSurviveWaves.OnWaveCompleted` | `public void OnWaveCompleted()` |
| 0.73 | `UICreditsRoot.CompleteFadeOut` | `public void CompleteFadeOut()` |
| 0.70 | `Objectives.LevelObjective.FlashObjective` | `public void FlashObjective()` |
| 0.70 | `Objectives.LevelObjective.ObjectiveStarted` | `public virtual void ObjectiveStarted()` |
| 0.70 | `Objectives.LevelObjectiveManager.TryAdvanceBonusObjective` | `public void TryAdvanceBonusObjective()` |
| 0.70 | `UILevelSelectFeature.CycleHighlightedBonusObjective` | `public void CycleHighlightedBonusObjective()` |
| 0.70 | `BNG.Damageable.onRespawn` | (UnityEvent field) |
| 0.70 | `TutorialManager.TriggerLevelRestart` | `public void TriggerLevelRestart()` |
| 0.70 | `UICutsceneSequence.EndInLevelSequence` | `public void EndInLevelSequence()` |
| 0.68 | `Enemy.EnemyHuman.CompleteKnockdownRecovery` | `public void CompleteKnockdownRecovery()` |
| 0.68 | `Enemy.EnemyHuman.CompleteRecoil` | `public void CompleteRecoil()` |
| 0.67 | `F2VRLeaderboards.OnScoreUploaded` | `private void OnScoreUploaded(LeaderboardScoreUploaded_t result, bool ioFailure)` |
| 0.66 | `F2VRLeaderboardPanel.FormatScore` | `private string FormatScore(int score)` |
| 0.66 | `AI.AIManager.ForceLosePlayer` | `public void ForceLosePlayer()` |
| 0.66 | `EnemyRadioManager.QueueWinMessage` | `public void QueueWinMessage()` |
| 0.65 | `BNG.Grabbable.RequestUnlockGrabbable` | `public virtual void RequestUnlockGrabbable()` |
| 0.65 | `BNG.Grabbable.UnlockGrabbable` | `public virtual void UnlockGrabbable()` |
| 0.65 | `BNG.HandPhysics.UnlockLocalPosition` | `public virtual void UnlockLocalPosition()` |
| 0.65 | `BNG.HandPhysics.UnlockOffset` | `public virtual void UnlockOffset()` |
| 0.65 | `BNG.VREmulator.UnlockCursor` | `public virtual void UnlockCursor()` |
| 0.65 | `BNG.WeaponSlide.UnlockBack` | `public virtual void UnlockBack()` |
| 0.65 | `BNG.WeaponSlide.UnlockSlidePosition` | `public virtual void UnlockSlidePosition()` |
| 0.65 | `ETFXPEL.ParticleEffectsLibrary.SpawnParticleEffect` | `public void SpawnParticleEffect(Vector3 positionInWorldToSpawn)` |
| 0.65 | `Enemy.EnemySpawner.ResetTimeOfLastSpawn` | `public void ResetTimeOfLastSpawn()` |
| 0.65 | `Enemy.EnemySpawner.SpawnEnemy` | `public void SpawnEnemy()` |
| 0.65 | `Enemy.LevelThreatController.Spawn` | `public virtual void Spawn()` |
| 0.65 | `Enemy.LevelThreatController.StartSpawnTimer` | `public virtual void StartSpawnTimer()` |
| 0.65 | `Enemy.LevelThreatController.StartSpawnTimerOnAlert` | `public void StartSpawnTimerOnAlert()` |
| 0.65 | `HUDQuickRestart.FillComplete` | `public void FillComplete()` |
| 0.65 | `LevelSpawner.Spawn` | `public virtual void Spawn()` |
| 0.65 | `Objectives.EnemyWaveBlueprint.onWaveContinue` | (UnityEvent field) |
| 0.65 | `Objectives.EnemyWaveBlueprint.onWaveStart` | (UnityEvent field) |
| 0.65 | `Objectives.LevelObjective.CanDisplayObjective` | `public virtual bool CanDisplayObjective()` |
| 0.65 | `Objectives.LevelObjective.IsObjectiveFailed` | `public virtual bool IsObjectiveFailed()` |
| 0.65 | `Objectives.LevelObjectiveDestroyHelicopter.ObjectiveStarted` | `public override void ObjectiveStarted()` |
| 0.65 | `Objectives.LevelObjectiveKillEnemyWave.ObjectiveStarted` | `public override void ObjectiveStarted()` |
| ... | 183 more | |

## signal (48)

| score | id | signature |
|---|---|---|
| 0.45 | `AudioObject.afterPlayEvent` | (UnityEvent field) |
| 0.45 | `BNG.Button.onButtonDown` | (UnityEvent field) |
| 0.45 | `BNG.Button.onButtonUp` | (UnityEvent field) |
| 0.45 | `BNG.Damageable.onDestroyed` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onBecomesClosestGrabbable` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onBecomesClosestRemoteGrabbable` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onButton1` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onButton1Down` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onButton1Up` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onButton2` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onButton2Down` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onButton2Up` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onNoLongerClosestGrabbable` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onNoLongerClosestRemoteGrabbable` | (UnityEvent field) |
| 0.45 | `BNG.GrabbableUnityEvents.onRelease` | (UnityEvent field) |
| 0.45 | `BNG.Lever.onLeverDown` | (UnityEvent field) |
| 0.45 | `BNG.Lever.onLeverUp` | (UnityEvent field) |
| 0.45 | `BNG.RaycastWeapon.onEjectMagazineEvent` | (UnityEvent field) |
| 0.45 | `BNG.RaycastWeapon.onPlayedEmptyShotEvent` | (UnityEvent field) |
| 0.45 | `BNG.TeleportDestination.OnPlayerTeleported` | (UnityEvent field) |
| 0.45 | `EnvironmentalHazardDestructible.onDestroyed` | (UnityEvent field) |
| 0.45 | `EnvironmentalHazardDropHazardDropper.onRelease` | (UnityEvent field) |
| 0.45 | `Fleece.GenericDrawstring.onHideContinueEvent` | (UnityEvent field) |
| 0.45 | `Fleece.GenericDrawstring.onHideGraphicsEvent` | (UnityEvent field) |
| 0.45 | `Fleece.GenericDrawstring.onShowContinueEvent` | (UnityEvent field) |
| 0.45 | `Fleece.GenericDrawstring.onShowGraphicsEvent` | (UnityEvent field) |
| 0.45 | `HiveGraphTicker.<OnTick>k__BackingField` | (UnityEvent field) |
| 0.45 | `InputManager.onInputDeviceChanged` | (UnityEvent field) |
| 0.45 | `InteractionObject.InteractionEvent.unityEvent` | (UnityEvent field) |
| 0.45 | `LevelCombatTimer.onTimerStarted` | (UnityEvent field) |
| 0.45 | `LevelController.onAnyEnemyKilled` | (UnityEvent field) |
| 0.45 | `LevelController.onInitializeFinished` | (UnityEvent field) |
| 0.45 | `LevelController.onIntroFinished` | (UnityEvent field) |
| 0.45 | `LevelController.onOverviewCameraStarted` | (UnityEvent field) |
| 0.45 | `LevelController.onPlayerLocatedFirstTime` | (UnityEvent field) |
| 0.45 | `PlayerClimbing.PlayerClimbPointPerch.onPerchStart` | (UnityEvent field) |
| 0.45 | `PlayerInteractable.onInteract` | (UnityEvent field) |
| 0.45 | `PlayerSecondarySpawner.onSpawnerUsed` | (UnityEvent field) |
| 0.45 | `SamEngineLibrary.Standalone.TwitchIntegration.TwitchConnectionFunctions.onChannelJoined` | (UnityEvent field) |
| 0.45 | `UICutsceneSequence.onCutsceneFinished` | (UnityEvent field) |
| 0.45 | `UISettingsRoot.onClose` | (UnityEvent field) |
| 0.45 | `UISettingsRoot.onOpen` | (UnityEvent field) |
| 0.45 | `UITab.onSelectedEvent` | (UnityEvent field) |
| 0.45 | `UITab.onUnselectedEvent` | (UnityEvent field) |
| 0.45 | `UITabGroup.onSelection` | (UnityEvent field) |
| 0.45 | `UIToggleButton.onRefresh` | (UnityEvent field) |
| 0.45 | `WaveSpawnGroup.onGroupAutoSpawned` | (UnityEvent field) |
| 0.45 | `WeaponPickup.onEnemyUnequip` | (UnityEvent field) |

## status (20)

| score | id | signature |
|---|---|---|
| 0.70 | `TossedEquipment.Freeze` | `public void Freeze()` |
| 0.65 | `BNG.TimeController.SlowTime()` | `public void SlowTime()` |
| 0.65 | `BNG.TimeController.SlowTime(float)` | `public virtual void SlowTime(float seconds)` |
| 0.64 | `EnemyWeaponToss.FreezeWeapon` | `private void FreezeWeapon()` |
| 0.64 | `PlayerWeaponToss.FreezeWeapon` | `private void FreezeWeapon()` |
| 0.60 | `AssistManager.SlowTimeAssistActive` | `public bool SlowTimeAssistActive()` |
| 0.60 | `BNG.TimeController.SlowTimeInputDown` | `public virtual bool SlowTimeInputDown()` |
| 0.60 | `F2VRCheatManager.SlowMoCheatActive` | `public bool SlowMoCheatActive()` |
| 0.60 | `PlayerHealthManager.IsSlowHealthRegenerating` | `public bool IsSlowHealthRegenerating()` |
| 0.59 | `F2VRCheatManager.ResetSlowMo` | `private void ResetSlowMo()` |
| 0.59 | `F2VRCheatManager.RestoreSlowMoFixedDeltaTime` | `private void RestoreSlowMoFixedDeltaTime()` |
| 0.59 | `F2VRCheatManager.UpdateSlowMo` | `private void UpdateSlowMo()` |
| 0.59 | `F2VRCheatManager.UpdateSlowMoFixedDeltaTime` | `private void UpdateSlowMoFixedDeltaTime(float scale)` |
| 0.59 | `PlayerHealthManager.UpdateSlowHealthRegen` | `private void UpdateSlowHealthRegen()` |
| 0.55 | `System.Runtime.Remoting.Contexts.Context.Freeze` | `public virtual void Freeze()` |
| 0.54 | `RootMotion.Demos.SlowMo.IsSlowMotion` | `private bool IsSlowMotion()` |
| 0.50 | `UnityEngine.ProBuilder.MeshOperations.MeshTransform.FreezeScaleTransform` | `public static void FreezeScaleTransform(ProBuilderMesh mesh)` |
| 0.44 | `System.Xml.XmlTextReaderImpl.ParseAttributeValueSlow` | `private void ParseAttributeValueSlow(int curPos, char quoteChar, XmlTextReaderImpl.NodeData attr)` |
| 0.42 | `Internal.Runtime.Augments.RuntimeThread.Sleep` | `public static void Sleep(int millisecondsTimeout)` |
| 0.42 | `System.Threading.Thread.Sleep` | `public static void Sleep(int millisecondsTimeout)` |

## ui (403)

| score | id | signature |
|---|---|---|
| 0.78 | `BNG.PointerEvents.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.78 | `BNG.VRKeyboard.PlayClickSound` | `public virtual void PlayClickSound()` |
| 0.78 | `UILevelCompleteRunVisualizers.OnMarkerHighlightedWithClick` | `public void OnMarkerHighlightedWithClick(UILevelCompleteRunIcon marker)` |
| 0.72 | `RootMotion.Demos.PickUp2Handed.OnPause` | `private void OnPause(FullBodyBipedEffector effectorType, InteractionObject interactionObject)` |
| 0.70 | `AudioObject.Pause` | `public virtual void Pause()` |
| 0.70 | `CurvedUI.CurvedUISettings.Click` | `public void Click()` |
| 0.70 | `ETFXPEL.UICanvasManager.UIButtonClick` | `public void UIButtonClick(ButtonTypes buttonTypeClicked)` |
| 0.70 | `LevelController.PauseLevel` | `public void PauseLevel()` |
| 0.70 | `RootMotion.FinalIK.InteractionSystem.PauseAll` | `public void PauseAll()` |
| 0.70 | `Sounds.SoundManager.PauseAll` | `public void PauseAll()` |
| 0.70 | `UIButtonSounds.Click` | `public void Click()` |
| 0.70 | `UILevelCompleteScreen.DisplayMenu` | `public void DisplayMenu()` |
| 0.70 | `UILevelSelectionRoot.ReturnToMainMenu` | `public void ReturnToMainMenu()` |
| 0.70 | `UISettingsRoot.OpenSubMenu` | `public void OpenSubMenu(UISettingsSubMenu menu)` |
| 0.70 | `UIStartScreenRoot.MenuAppeared` | `public void MenuAppeared()` |
| 0.68 | `BNG.VRTextInput.OnInputSelect` | `public void OnInputSelect()` |
| 0.68 | `CurvedUI.CurvedUIInputFieldCaret.OnSelect` | `public void OnSelect(BaseEventData eventData)` |
| 0.68 | `CurvedUI.CurvedUITMPInputFieldCaret.OnSelect` | `public void OnSelect(BaseEventData eventData)` |
| 0.68 | `DinoFractureDemo.SceneInteractionWidget.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.68 | `TMPro.TMP_ScrollbarEventHandler.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.68 | `UnityEngine.EventSystems.EventTrigger.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.65 | `BNG.TimeController.ResumeTime` | `public void ResumeTime()` |
| 0.65 | `BNG.Tooltip.UpdateTooltipPosition` | `public virtual void UpdateTooltipPosition()` |
| 0.65 | `CurvedUI.CurvedUIRaycaster.Click` | `public void Click()` |
| 0.65 | `DanVideoRecorderInterfacer.ShouldPauseRecording` | `public bool ShouldPauseRecording()` |
| 0.65 | `RootMotion.FinalIK.InteractionSystem.PauseInteraction` | `public bool PauseInteraction(FullBodyBipedEffector effectorType)` |
| 0.65 | `RootMotion.FinalIK.InteractionSystem.ResumeAll` | `public void ResumeAll()` |
| 0.65 | `UIButtonSounds.Hover` | `public void Hover()` |
| 0.64 | `RootMotion.FinalIK.InteractionSystem.InteractionPause` | `private void InteractionPause(FullBodyBipedEffector effector, InteractionObject interactionObject)` |
| 0.64 | `UISettingsRebindUI.CloseMenu` | `private void CloseMenu()` |
| 0.64 | `VR_IKAnimationProcessing.mainMenuInitializeIK` | `private void mainMenuInitializeIK()` |
| 0.63 | `TMPro.TMP_Dropdown.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `TMPro.TMP_InputField.OnControlClick` | `public void OnControlClick()` |
| 0.63 | `TMPro.TMP_InputField.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `Unity.VisualScripting.UnityMessageListener.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `Unity.VisualScripting.UnityOnPointerClickMessageListener.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.Playables.PlayableBehaviour.OnBehaviourPause` | `public virtual void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.ActivationControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.BasicPlayableBehaviour.OnBehaviourPause` | `public virtual void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.DirectorControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.ParticleControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.PrefabControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.TimeControlPlayable.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.Timeline.TimeNotificationBehaviour.OnBehaviourPause` | `public override void OnBehaviourPause(Playable playable, FrameData info)` |
| 0.63 | `UnityEngine.UI.Button.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UI.Dropdown.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UI.InputField.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UI.Toggle.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.63 | `UnityEngine.UIElements.PanelEventHandler.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.62 | `AudioTextSynchronizer.Demo.Demo.PlayPause` | `private void PlayPause()` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.Inputs.Simulation.XRDeviceSimulator.OnMenuCanceled` | `private void OnMenuCanceled(InputAction.CallbackContext context)` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.Inputs.Simulation.XRDeviceSimulator.OnMenuPerformed` | `private void OnMenuPerformed(InputAction.CallbackContext context)` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.Inputs.Simulation.XRDeviceSimulator.OnPrimary2DAxisClickCanceled` | `private void OnPrimary2DAxisClickCanceled(InputAction.CallbackContext context)` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.Inputs.Simulation.XRDeviceSimulator.OnPrimary2DAxisClickPerformed` | `private void OnPrimary2DAxisClickPerformed(InputAction.CallbackContext context)` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.Inputs.Simulation.XRDeviceSimulator.OnSecondary2DAxisClickCanceled` | `private void OnSecondary2DAxisClickCanceled(InputAction.CallbackContext context)` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.Inputs.Simulation.XRDeviceSimulator.OnSecondary2DAxisClickPerformed` | `private void OnSecondary2DAxisClickPerformed(InputAction.CallbackContext context)` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.UI.BodyUI.HandMenu.OnMenuHidden` | `private void OnMenuHidden()` |
| 0.62 | `UnityEngine.XR.Interaction.Toolkit.UI.BodyUI.HandMenu.OnMenuVisible` | `private void OnMenuVisible()` |
| 0.62 | `TouchWalls.EffectorLink.OnInteractionResume` | `private void OnInteractionResume(FullBodyBipedEffector effectorType, InteractionObject interactionObject)` |
| 0.60 | `AudioTextSynchronizer.TextSynchronizer.Pause` | `public void Pause()` |
| ... | 343 more | |

