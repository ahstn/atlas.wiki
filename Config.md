## Reading Configuration
To atlas against a config file containing the required build projects, run the following command:
```yaml
atlas config --file project.yaml
```
By default the current working directory will be the first location atlas looks for the file you specify. If it can't find the file there, it will then try to open the file from it's config home (~/.config/atlas).

The goal of this is too allow easy and quick switching between multiple config files to allow developers to save multiple build lists, rather than making minor changes to one config file each time.

## Constructing Configuration
The config file(s) act as a set of requirements or steps that you, the user, want to happen. In order to switch between applications, they must have a common parent directory. For most users this will likely be your ~/git/ folder. Atlas next expects an array with each project and how you wish to build, package and run each application.

A full example can be seen in the repository's root, but for the sake of this document here is quick overview of the application element's structure:
```yaml
    # Subject to change. 
    # Repo will always have the most up to date example.
    docker:
      dockerfile: ./auth/Dockerfile
      enabled: false
    name: auth
    repo: "https://github.com/ahstn/auth"
    tasks:
      - clean
      - build
    package:
      enabled: false
      parameters: "-Drpm.version=1"
      subdir: "package/"
    test: false
```