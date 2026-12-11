# Apple Boy

Apple Boy, un proyecto basado en [Sileo](https://github.com/Sileo/Sileo).

Este repositorio parte de una copia del código de Sileo (commit `c9f70158a037dc76b91c450e72af2de0514dd3ee`, octubre de 2024). El README original de Sileo está en [SILEO_README.md](SILEO_README.md).

## Licencia

El código de Sileo se distribuye bajo la licencia que está en [LICENSE](LICENSE), con copyright de "the Sileo Project". Esa licencia y sus avisos de copyright se mantienen sin cambios.

This product includes software developed by the Sileo Team.

## Dependencia DepictionKit

Sileo trae `Deps/DepictionKit` como submódulo de git. Este repositorio usa el formato SHA-256 de git y no puede guardar ese submódulo, así que hay que descargarlo a mano antes de compilar:

```sh
git clone https://github.com/RepositoryStandards/DepictionKit.git Deps/DepictionKit
git -C Deps/DepictionKit checkout 1ae6ad6ad6f8a7fc3194683c865d3f4b5a4072f9
```
