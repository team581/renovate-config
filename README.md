# Team 581 Renovate config

Enable the [Mend Renovate GitHub app](https://github.com/apps/renovate) for your repository, then add or update its `renovate.json`:

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>team581/renovate-config"]
}
```

## Match WPILib vendor dependencies

Add `github>team581/renovate-config:wpilib` to `extends`:

```json
{
	"extends": ["github>team581/renovate-config", "github>team581/renovate-config:wpilib"]
}
```

This matches `vendordeps/*.json` files with a `jsonUrl`, including those in robot subprojects.

## Automerge updates covered by CI

Add `github>team581/renovate-config:automerge-ci` to `extends` to automerge digest/patch/minor updates to npm, mise, and GitHub Actions dependencies.
