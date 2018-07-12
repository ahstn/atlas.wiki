## Configuration Consumption
To execute atlas against a config file containing the required build projects, run the following command:
```yaml
atlas config --file project.yaml
```
By default the current working directory will be the first location atlas looks for the file you specify. If it can't find the file there, it will then try to open the file from it's config home (~/.config/atlas).

The goal of this is too allow easy and quick switching between multiple config files to allow developers to save multiple build lists, rather than making minor changes to one config file each time.

## Constructing Configuration
The config file(s) act as a set of requirements or steps that you, the user, want to happen. In order to switch between applications, they must have a common parent directory. For most users this will likely be your ~/git/ folder. Atlas next expects an array with each project and how you wish to build, package and run each application.

Perhaps the most import aspect to keep in mind is that the configuration, like Ansible tasks, acts as the user's desired end state. Rather than a recipe of how Atlas should achieve the user's goals. This allows the configuration to remain only as a description of what the user needs for a build. The upside to this is the configuration stays powerful in what in can do, yet simple in the overall scope. Keeping things maintainable and less complex for the end user.

A full example can be seen in the repository's root, but for the sake of this document here is a quick example:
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
A quick overview of this example:
* Most extra steps are optional (packaging, docker builds, running tests, etc).
* Docker can be used with or instead of the application's native build tool (i.e. go build, maven, npm, etc).
  * The application Dockerfile doesn't necessarily have to live in the same folder, but can be copied in just for the build.
* Git repositories can be specified for quick umbrella Git tasks (clone, checkout, commit, etc).
* The task array serves as the steps you want the native build tool to execute.