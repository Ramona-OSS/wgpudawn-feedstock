About wgpudawn-feedstock
========================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/wgpudawn-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/hmaarrfk/wgpudawn

Package license: BSD-2-Clause

Summary: WebGPU for Python, on Dawn. A standalone build of the wgpu-py API with a Dawn backend.

Development: https://github.com/hmaarrfk/wgpudawn

wgpudawn provides the wgpu-py API for WebGPU in Python, implemented on
top of Google's Dawn instead of wgpu-native. It is a cffi extension
linked against Dawn's webgpu.h and native C++ API.

Current build status
====================


<table><tr>
    <td>GitHub Actions</td>
    <td>
      <a href="https://github.com/ramona-oss/wgpudawn-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/wgpudawn-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-wgpudawn-green.svg)](https://anaconda.org/ramonaoptics/wgpudawn) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/wgpudawn.svg)](https://anaconda.org/ramonaoptics/wgpudawn) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/wgpudawn.svg)](https://anaconda.org/ramonaoptics/wgpudawn) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/wgpudawn.svg)](https://anaconda.org/ramonaoptics/wgpudawn) |

Installing wgpudawn
===================

Installing `wgpudawn` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install wgpudawn
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install wgpudawn
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add wgpudawn
# for installing globally
pixi global install wgpudawn
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `wgpudawn` available on your platform:

<details>
<summary>With conda</summary>

```
conda search wgpudawn --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search wgpudawn --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search wgpudawn --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search wgpudawn --channel ramonaoptics

# List packages depending on `wgpudawn`:
mamba repoquery whoneeds wgpudawn --channel ramonaoptics

# List dependencies of `wgpudawn`:
mamba repoquery depends wgpudawn --channel ramonaoptics
```

</details>




Updating wgpudawn-feedstock
===========================

If you would like to improve the wgpudawn recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/wgpudawn-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@hmaarrfk](https://github.com/hmaarrfk/)

