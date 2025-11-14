# Satellite Passes Challenge

Your mission, [should you choose to accept it](https://www.youtube.com/watch?v=0TiqXFssKMY), is to build a utility
that uses a satellite tracking API to issue commands when specific satellites are passing over a given location.

## Table of Contents

- [Satellite Passes Challenge](#satellite-passes-challenge)
  - [Table of Contents](#table-of-contents)
  - [Requirements](#requirements)
    - [Must Haves](#must-haves)
    - [Tasks](#tasks)
    - [Optional Tasks](#optional-tasks)
  - [Questions?](#questions)

## Requirements

Special attention will be given to:

- Requirement compliance.
- Overall code formatting, readability, and elegance.
- The quality of the documentation.
- Design choices and trade-offs.

You can find in the following sections the list of must-haves and optional tasks.
The optional tasks are really optional and are here for you to shine on points that you are the most comfortable with.
We don’t expect you to do all of them.

While we expect this to take 4-6 hours, you are welcome to spend as much time as you’d like to showcase your skills.

The solution should be hosted on a **private** GitHub or GitLab repository and shared with `hiring@loftorbital.com`.

### Must Haves

- Let's get fancy and use modern **Python** (>= 3.12).
- A **Dockerfile** and/or **docker-compose.yml** file should be provided to make the whole setup portable and easy to use.
- A `Makefile` should be provided to interact with the project.
- Additional libraries can be selected at will.
- A **README.md** file is expected to detail the chosen solution and how to run it.
- Relevant **unit tests** should be provided (using **pytest**).
- Use [Python type annotations](https://docs.python.org/3/library/typing.html).

### Tasks

Your team is asked to work on a secret project: light up the office's lab with different colors depending on which satellites are passing over it. The lighting hardware is already in place, and the only thing missing is the software to control it.

You should build a Python utility that:
- Consumes a configuration file (written in the language of your choice: JSON, YAML, TOML, etc.) containing *at least* a list of satellites (each associated with a unique color) and a unique location for the lab (latitude and longitude)
- Uses a public API (like https://www.n2yo.com/api/, https://satellites.fly.dev/, etc) to continuously check if one ore multiple satellites from the list are passing over the location
- If one or multiple satellites are passing over the location, issue a command every 10 seconds in the form of `NORAD_ID_0: color_0, NORAD_ID_1: color_1, .., NORAD_ID_N: color_N` (e.g. `25544: blue, 48915: pink`). This command must be sent to the configured output(s): `STDOUT`, a file, or a TCP connection, depending on user configuration. You can use `STDERR` for logging if needed.

After completing the utility:
- Discuss what you would change to the app or what feature you would add if it became a long-term project.

### Optional Tasks

- Provide a script or CI/CD pipeline declaration of your choice (GitLab CI, Travis CI, GitHub actions, Jenkins, ...) that automates linting, type checking (with mypy), and run tests.
- Isolate the dev and prod environment (for example, by using multi-stage container builds)
- Discuss how you would plan future deployment/maintenance.
- Implement support for additional output formats or protocols (e.g. UDP, WebSocket), or simultaneous output to multiple endpoints.

## Questions?

Just [reach out](mailto:hiring@loftorbital.com)!

This README file will self-destruct in five seconds. Good luck!
