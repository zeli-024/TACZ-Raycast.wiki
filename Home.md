# What is this?
**[TaCZ] Raycast** is a fork of [[TaCZ] Bullet Improvement](https://www.curseforge.com/minecraft/mc-mods/tacz-bullet-improvement).

The original mod created the main instant-hit system, including raycasting, tracers, piercing, configurable range, and TaC:Z impact handling.

I kept the original features then applied fixes for issues found in the original mod’s NeoForge 1.0.4 beta. More features may be added later without straying too far from the mod’s original purpose.

I will only continue maintaining and updating this mod until one of the following: 1. I finish my planned features, 2. Posche updates the original mod, 3. Posche asks me to step down.

- While they gave me permission to fork their mod, my only intention is to keep it working and improve it. 

# What does it do?
When Raycast is enabled, eligible bullets resolve their hit immediately along the direction they were fired.

The detected hit is passed through TaC:Z’s normal entity or block impact method, while the processed bullet entity is removed. Explosive rounds can be skipped so they keep their normal travel and fuse behavior.



<details>
<summary><strong>Changes from the original 1.0.4 beta</strong></summary>

### NeoForge config fix

The original beta still contained references to Forge’s old `ForgeConfigSpec` types.

Version 1.0.0 replaces them with NeoForge’s `ModConfigSpec` types.

### `startPos` crash fix

The bullet’s starting position could be missing when a hit was passed back to TaC:Z.

The fork restores `startPos` from the bullet’s current position when needed.

### Damage multiplier fix

The original beta applied `damageMultiplier` before checking whether:

- Raycast was enabled.
- The bullet was already processed.
- An explosive round should be skipped.

The fork performs these checks first, so the multiplier only affects bullets actually handled by Raycast.

### Default damage

The default damage multiplier was changed from `0.5` to `1.0`.

This keeps the damage set by TaC:Z or the installed gun pack unless changed manually.

### Repackaging

The fork uses its own mod ID, package, and config file so issues caused by my changes are directed to me instead of the original author.

<details>
<summary><strong>Features kept from the original</strong></summary>

- Entity and block raycasting.
- Configurable maximum range.
- Explosive projectile exclusion.
- Base TaC:Z piercing support.
- End Rod tracer effect.
- Headshot check.
- TaC:Z entity and block impact calls.
- Removal of processed bullet entities.

</details>

</details>



<details>
<summary><strong>Compatibilities</strong></summary>

Version 1.0.0 has partial compatibility with TaC:Z Tweaks.

Hits are passed through TaC:Z’s normal impact methods, allowing some Tweaks and addon hooks to run. However, Raycast cancels normal `onBulletTick` processing.

Because of that:

- Whizz and flyby sounds do not work normally.
- Tweaks’ separate entity and block piercing rules are not used.
- Features requiring a travelling bullet may not run.
- Some Tweaks versions may conflict with the Raycast mixin.

Immersive Ballistics can be used alongside this setup, but this should not be taken as full TaC:Z Tweaks compatibility.

<details>
<summary><strong>Immersive Ballistics note</strong></summary>

Tested version: **Immersive Ballistics NeoForge 1.4-ALPHA-8+1.21.1**

Immersive Ballistics may crash if its hardcoded `VertexFormatElement` ID `10` is already occupied.

Using `VertexFormatElement.findNextId()` instead fixed the crash in my private testing.

This is only a suggestion for the Immersive Ballistics author. **I will not be distributing my private patch.**

</details>

</details>



<details>
<summary><strong>Future plans</strong></summary>

- Replace the End Rod tracer with a client-only visual based on TaC:Z’s kinetic bullet.
- Improve headshot detection around entity hitboxes.
- Restore TaC:Z Tweaks’ whizz and flyby sounds using the Raycast path.
- Support TaC:Z Tweaks’ entity and block piercing rules.

</details>



# Permission and credit

Please visit the [original mod page](https://www.curseforge.com/minecraft/mc-mods/tacz-bullet-improvement) and support [Posche](https://www.curseforge.com/members/posche/projects).

You can also join [Posche’s Discord](https://discord.com/invite/DXQrxpV7dS). You may find me there if you need to report an issue with this fork.


<details>
<summary><strong>Approval and technical details</strong></summary>

![Conversation with Posche](https://cdn.modrinth.com/data/cached_images/5a3e5e6b9ab9cda8b8cce6a139e775baa18ed96a_0.webp)

- Mod ID: `tacz_raycast`
- Package: `dev.zeli.taczraycast`
- Config: `tacz-raycast-server.toml`

I repackaged the mod so problems caused by my changes are directed to me instead of the original author.

</details>