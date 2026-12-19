<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/env-ViZDoom-turbo/turbo/logo.png" alt="env-ViZDoom-turbo" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🚀 Blazing-fast ViZDoom fork with native vectorization and preprocessing 🚀</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/env-ViZDoom-turbo/actions/workflows/turbo-ci.yml?query=branch%3Aturbo"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/env-ViZDoom-turbo/turbo-ci.yml?branch=turbo&amp;label=CI" alt="CI workflow status on turbo" /></a>
  <a href="https://pypi.org/project/env-vizdoom-turbo/"><img src="https://img.shields.io/pypi/v/env-vizdoom-turbo?label=PyPI" alt="Latest env-vizdoom-turbo version on PyPI" /></a>
  <a href="https://github.com/tsilva/env-ViZDoom-turbo/blob/turbo/turbo/pyproject.toml"><img src="https://img.shields.io/badge/Python%20%28PyPI%29-3.14-blue" alt="Published wheels require Python 3.14" /></a>
  <a href="https://github.com/tsilva/env-ViZDoom-turbo/blob/turbo/turbo/LICENSE"><img src="https://img.shields.io/badge/Turbo-MIT-blue" alt="MIT license for turbo additions" /></a>
</p>

env-ViZDoom-turbo is a Gymnasium vector environment for running independent
ViZDoom games in parallel. Use it for batched reinforcement-learning
experiments with native stepping and configurable observation preprocessing.

## Quickstart

With Python 3.11–3.14 and uv, install it in your project:

```bash
uv add env-vizdoom-turbo
```

```python
import gymnasium as gym

env = gym.make_vec(
    "env_vizdoom_turbo:EnvViZDoomTurbo-v0",
    game="VizdoomBasic-v1",
    num_envs=2,
)
try:
    observations, infos = env.reset(seed=7)
    print(observations.shape)
finally:
    env.close()
```

The example uses bundled Freedoom assets. Supply the appropriate IWAD for
scenarios that require commercial Doom. Terminal lanes retain their final
observation until you explicitly reset them.

See the [usage guide](https://github.com/tsilva/env-ViZDoom-turbo/blob/turbo/docs/turbo-usage.md)
for preprocessing, masked resets, compatibility, and training examples.

## License

The [turbo additions](https://github.com/tsilva/env-ViZDoom-turbo/blob/turbo/turbo/LICENSE)
are MIT licensed. ViZDoom and its ZDoom-derived engine retain their upstream terms.
