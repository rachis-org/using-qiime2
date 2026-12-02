(workshop-container)=
# How to use the workshop container


````{margin}
```{admonition} Teaching workshops
:class: tip
Find some tips and resources for teaching workshops [here](#teach-a-workshop).
```
````

Using a workshop container will enable you (or your students) to use [QIIME 2](https://qiime2.org), [MOSHPIT](https://moshpit.qiime2.org), or another distribution on the command line or through Jupyter Lab in a containerized environment that should be consistent across different host operating systems (i.e., whether you're running on macOS, Linux, or Windows).

We recommend using either [Podman](https://podman.io) or [Docker](https://docker.com).
Before you jump in, follow the "Get Started" (i.e., install) instructions for one or the other on the project's website, and confirm that it's working according to Podman's or Docker's instructions.
(We don't link to their instructions here so that we don't send you to an outdated link.)

```{admonition} Podman versus Docker
:class: dropdown, question
We don't take much of a stance on whether Podman or Docker is a better tool for running these containers - teaching with either is still pretty new to us.

Podman seems to have some interesting benefits though, including ease of transition to paid cloud environments (via [Kubernetes](https://www.digitalocean.com/products/kubernetes)) if you need more computational resources than you have access to.
Podman also doesn't require that you have root/admin access on the computer where you're using it, so may work better if you're using computer hardware that is administered by others (such as a laptop computer owned and maintained by your employer).

You can find a perspective on the differences between the two from the developers of Podman [here](https://www.redhat.com/en/topics/containers/what-is-podman#podman-vs-docker).
```

````{margin}
```{admonition} Video
:class: tip
The first ~15 minutes of [this video](https://www.youtube.com/watch?v=-NrzA8BcQxQ) illustrate interacting with our workshop container from a 2024 [QIIME 2](xref:rachis-news-target#term-qiime-2) workshop.
Some things have been improved since then - for example, you can now view [Visualizations](xref:rachis-news-target#term-visualization) by double-clicking them in Jupyter Lab file viewer - but the general idea is similar.

The specific quay.io URLs referenced in the video should work, but referring to the URLs referenced below will ensure that you're using the most recent workshop containers.
```
````

(pull-workshop-image)=
## Pull the container image

After installing Docker or Podman, we next need to pull (i.e., download) the image that contains the environment for your distribution.
Copy/paste the relevant commands.

`````{tab-set}
````{tab-item} Docker instructions

First, open Docker Desktop.

Then, in a command terminal, run:

```shell
docker \
 image \
 pull quay.io/qiime2/<distribution>-workshop:<epoch>
```
````

````{tab-item} Podman instructions

The first time you start podman, you'll need to run the following command:

```shell
podman machine init
```

Then, each time you restart your computer, you'll need to run:

```shell
podman machine start
```

Then, run:

```shell
podman \
 image \
 pull quay.io/qiime2/<distribution>-workshop:<epoch>
```
````
`````

The above commands will require modification to replace `<distribution>` with the [distribution](xref:rachis-news-target#term-distribution) that you'd like to install, and to replace `<epoch>` with the [epoch](xref:rachis-news-target#term-epoch) that you'd like to install.
As of the 2026.10 epoch, the distributions with workshop containers are `qiime2` (QIIME 2), `moshpit` ([MOSHPIT](xref:rachis-news-target#term-moshpit)), `tiny` (the *Tiny Distribution*), and `pathogenome`; the [rachis-library quickstart](https://library.rachis.org/quickstart) describes each of them.
For example, if you'd like to install the MOSHPIT distribution (`moshpit`) from the 2026.10 epoch, your quay.io URL would look like:

```
quay.io/qiime2/moshpit-workshop:2026.10
```

You can browse our container collection on quay.io at https://quay.io/organization/qiime2.

```{tip}
If you're teaching a workshop on QIIME 2, MOSHPIT, or [`rachis`](https://rachis.org) and want to provide specific instructions to your students on how to download a container without requiring them to adapt commands (e.g., replace `<distribution>` with `moshpit`), you can feel free to download and modify the contents of this file.
You can download the Markdown source (`.md` file) for this page above (click the ⬇ button toward the top of the page).
```

(create-volume)=
## Create a data storage volume

Next, we create a volume that will be used to store any data we generate during our analysis.
Data that you create in this volume will persist and be available the next time you start the container.

`````{tab-set}
````{tab-item} Docker
```shell
docker volume create workshop-data
```
````
````{tab-item} Podman
```shell
podman volume create workshop-data
```
````
`````

(start-container)=
## Start the container

Next, we'll start the container.

`````{tab-set}

````{tab-item} Docker
```shell
docker container run \
  -itd \
  --rm \
  -v workshop-data:/home/qiime2/data \
  --name workshop-container \
  -p 8889:8888 \
  quay.io/qiime2/<distribution>-workshop:<epoch>
```
````

````{tab-item} Docker on Apple M-series
```shell
docker container run \
  -itd \
  --rm \
  -v workshop-data:/home/qiime2/data \
  --name workshop-container \
  -p 8889:8888 \
  --platform "linux/amd64" \
  quay.io/qiime2/<distribution>-workshop:<epoch>
```
````

````{tab-item} Podman
```shell
podman container run \
  -itd \
  --rm \
  -v workshop-data:/home/qiime2/data \
  --name workshop-container \
  -p 8889:8888 \
  quay.io/qiime2/<distribution>-workshop:<epoch>
```
````

````{tab-item} Podman on Apple M-series
```shell
podman container run \
  -itd \
  --rm \
  -v workshop-data:/home/qiime2/data \
  --name workshop-container \
  -p 8889:8888 \
  --platform "linux/amd64" \
  quay.io/qiime2/<distribution>-workshop:<epoch>
```
````
`````

Again, you'll need to update `<distribution>` and `<epoch>` as described above.

:::{tip} Upgrading from an earlier version of these instructions
:class: dropdown
Earlier versions of these instructions stored your work in a volume named `qiime2-workshop`, mounted as your whole home directory.
To bring that work into your new data storage volume, add `-v qiime2-workshop:/home/qiime2/old-data` to the command above the next time you start the container, and then copy what you want to keep from `old-data` into `data` (for example, `cp -r ~/old-data/gut-to-soil ~/data/`).
Once you've copied what you need, start the container without that option, and remove the old volume with `docker volume rm qiime2-workshop` (or `podman volume rm qiime2-workshop`).
:::

## Interact with Jupyter Lab

Once the container is running, you can interact with it by opening the following link: http://localhost:8889
This will open a Jupyter Lab window in your web browser.
Keep your work in the `data` folder, which is your data storage volume: everything else in the container is reset each time you start it.

### Using the command line

In the Jupyter Lab window, click the *Terminal* button toward the bottom right.
(Look for a black box with a `$` symbol in it.)

You'll then have command line access to the [`rachis`](xref:rachis-news-target#term-rachis) distribution that you installed.

````{margin}
```{include} ../_snippets/rachis-command-tip.md
```
````

The terminal starts in your home directory (`~`), so change into the `data` folder before you start working:

```shell
cd data
```

Then, run the following command:

```shell
rachis info
```

This provides information on your environment, including the versions of `rachis`, Python, and the installed [plugins](xref:rachis-news-target#term-plugin).

```{figure} ../_static/workshop-qiime-info.png
:label: fig-workshop-qiime-info
:alt: A Jupyter Lab window at localhost:8889 with the file browser on the left and a terminal on the right, showing the output of qiime info: the system versions (Python 3.12.13, Parsl 2026.2.23, rachis release 2026.7) and the start of the list of installed plugins.

**The workshop container in Jupyter Lab.** The Jupyter Lab window in the QIIME 2 2026.7 workshop container, with the file browser on the left and a terminal on the right after running `qiime info` (in a QIIME 2 container, the same as `rachis info`).
If your terminal shows output like this, your container is working.
Source: https://doi.org/10.5281/zenodo.23237291.
```

To start getting a feel for what you can do with your [deployment](xref:rachis-news-target#term-deployment), run:

```shell
rachis --help
```

This provides a list of the available plugins.
To learn more about what you can do with one of them (for example, the `feature-table` plugin), call:

```shell
rachis feature-table --help
```

This will display a list of actions (i.e., commands) that are available in that plugin.
To learn how to use one, for example `filter-samples`, call:

```shell
rachis feature-table filter-samples --help
```

That will provide help text and a list of examples that illustrate how to use the command to achieve different goals.

```{figure} ../_static/workshop-metadata-tabulate.png
:label: fig-workshop-metadata-tabulate
:alt: A Jupyter Lab window with the gut-to-soil folder open in the file browser and sample-metadata.qzv open in a tab, showing an interactive metadata table with a search box, column types (categorical, numeric) and the first rows of sample metadata.

**Viewing a Visualization in Jupyter Lab.** Double-clicking a Visualization (a `.qzv` file) in the Jupyter Lab file browser opens it in a new tab.
This one is the result of running `qiime metadata tabulate` on the gut-to-soil tutorial's sample metadata in the QIIME 2 2026.7 workshop container, which is a good way to review your metadata as `rachis` sees it.
Source: https://doi.org/10.5281/zenodo.23237291.
```

You can return to this document when you need to start, stop, or update your container.

## Stopping the container

When you're no longer using the container, you can stop it as follows:

`````{tab-set}
````{tab-item} Docker
```shell
docker container stop workshop-container
```
````

````{tab-item} Podman
```shell
podman container stop workshop-container
```
````
`````

If using Docker, once you're done using your container and don't have any other containers running, it's a good idea to quit Docker so it's not using resources unnecessarily.

(build-the-workshop-image)=
## Building the image locally (optional; experts only ♦♦)

**Expert users** may ultimately be interested in modifying the image used here.
This can be done with `docker` as follows.
[Pulling the image](#pull-workshop-image) will be quicker and easier.

First, download the Dockerfile for the workshop container.
```shell
wget https://raw.githubusercontent.com/qiime2/distributions/refs/heads/dev/Dockerfile.workshop
```

Then, edit the file to specify the epoch (e.g., 2026.10) and distribution (e.g., `qiime2`) that you want to build your container for.

Next, make sure that the Docker daemon is running (e.g. by launching Docker Desktop).

Finally, build the image.

`````{tab-set}
````{tab-item} Standard Instructions
```shell
docker image build -t my-image-name .
```
````
````{tab-item} M-series Mac Instructions
```shell
docker image build -t my-image-name --platform "linux/amd64" .
```
````
`````
