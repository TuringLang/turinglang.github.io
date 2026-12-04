<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://turinglang.org/assets/logo/turing-logo-dark.svg">
    <img src="https://turinglang.org/assets/logo/turing-logo-light.svg" alt="Turing.jl logo" width="300">
  </picture>
</p>
<p align="center"><i>Bayesian inference with probabilistic programming</i></p>

# `Turing.jl` Website

This repository contains the quarto source for the `Turing.jl` website. 

To get started with the `Turing.jl` website locally, you'll need to have the following prerequisite installed:

- [Quarto](https://quarto.org/docs/download/)

Once you have this prerequisite installed, you can follow these steps:

1. Clone this repository:

    ```bash
    git clone https://github.com/TuringLang/turinglang.github.io.git
    ```

2. Navigate into the cloned directory:

    ```bash
    cd turinglang.github.io
    ```

3. Preview the website using Quarto Preview:

    ```bash
    quarto preview
    ```
This will launch a local server at http://localhost:4200/, which you can view in your web browser by navigating to the link shown in your terminal.

4. Render the website locally:

    ```bash
    quarto render
    ```
This will render the full website in `_site` folder.

## Pull request previews

Open the **PR Preview Workflow** run to download the `website-preview` artifact. For branches in this repository, the run summary also links to a hosted preview.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
