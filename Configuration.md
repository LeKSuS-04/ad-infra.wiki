### Why multiple files?

There are 2 configuration files: `config.yaml` and `teams.yaml`. I've made a decision to separate them to make it easier to collect information from teams. `teams.yaml` is meant to have **only information provided by teams themselves**. This might come in handy when you have some separate service for teams to register, where they enter their team information, such as team name. In that case, you can just copy output from that service (if it has the correct format, of course) and use it in this script. On the other hand, `config.yaml` contains game and infrastructure configuration and usually must be filled by the admins by hand.

### Configuration examples
<details>
<summary>config.yaml</summary>

```yaml
yandex_cloud:
  # Folder to create resources in.
  # More information: https://cloud.yandex.com/en/docs/resource-manager/operations/folder/get-id.
  folder_id: your_folder_id_here

  # Zone to create resources in.
  # More information: https://cloud.yandex.com/en/docs/overview/concepts/geo-scope.
  zone: ru-central1-a

  # Can be generated via `yc iam create-token`.
  # More information: https://cloud.yandex.com/en/docs/iam/operations/iam-token/create.
  iam_token: your_iam_token_here

# Directory in `./resources` that contains distributable checkers and services.
src_dirname: ad-services

# Resources for virtual machines. Each field can accept either integer value, representing
# desired dedicated resources for machine, or on of literals "tiny", "auto" or "generous"
# Also each of VM fields themselves (and even the root, `vurtual_machines`) can accept literals,
# which will apply that value for all children. Literal values make this script to auto-estimate
# required amount of resourses for each VM based on different facts it can find.
virtual_machines:
  jury:
    cores: 4
    ram_gb: 4
    ssd_gb: 20
  vpn:
    cores: auto
    ram_gb: generous
    ssd_gb: 15
  vulnbox: auto
  bastion: tiny

# Credentials from various ForcAD web interfaces.
admin:
  username: admin
  password: password

game:
  # Round duration in seconds.
  round_time: 30

  # Timestamp to launch checkers and open network (allows players to attack
  # each other, submit flags, etc.).
  # It is recommended to schedule this at least 15 minutes after deploying
  # infrastructure, since the jury usually is deployed and configured faster than
  # vulnboxes, resulting in lower initial SLA for participants.
  # Format:   YYYY-MM-DD hh-mm-ss
  start_time: 2023-12-31 12:00:00
  timezone: Europe/Moscow

  # Default score for tasks.
  default_score: 2500

  # Flag lifetime in rounds.
  flag_lifetime: 5

  # Sets how much points team is earning for an attack (the higher the hardness,
  # the bigger raiting change is). Recommended value range is [5; 20].
  game_hardness: 10.0

  # States if whether a team earns points by attacking zero-rating victium.
  inflation: true

# Description of each task for checksystem. Properties are described below:
# name:
#   Name of the service, shown on scoreboard.
# checker:
#   Path to checker, relative to `<src_path> / checkers`.
# checker_timeout:
#   Timeout in seconds for each checker action. As checker performs at least 3
#   actions each round (check, put, get), it is recommended to set `game.round_time`
#   to the value at least 3 times greater than max `checker_timeout`.
# checker_type:
#   Underscore-separated tags that describe checker. More info here, in description
#   of `checker_type` option:
#   https://github.com/pomo-mondreganto/ForcAD/tree/master#configuration
# puts:
#   Amount of flags to put each round.
# gets:
#   Amount of flags to check each round.
# places:
#   Amount of possible places for flag in service.
# env_path: [optional]
#   Path or combination of paths to be prepended to `PATH` env variable.
tasks:
  - name: test_basic_service
    checker: test_service/checker.py
    checker_timeout: 10
    checker_type: hackerdom
    puts: 2
    gets: 2
    places: 5

  - name: test_gevent_service_1
    checker: test_service/gevent_checker.py
    checker_timeout: 10
    checker_type: gevent
    puts: 2
    gets: 2
    places: 5

teams:
  # Whether or not an NPC player is added.
  add_npc: true

  # Amount of players in each team; used to generate correct amount of VPN configs per team.
  players_per_team: 5

  # Password from zip archives with README-s and vpn configs for teams. Can be set to `null` or `~`
  # to create unprotected archives.
  archive_password: null

  # Jinja template for README.md file for each team. Available variables:
  # team:
  #   model `TeamConfig` from ./script/models/teams.py.
  # config:
  #   model `Config` from ./script/models/config.py.
  # forcad:
  #   model `ForcadConfig` from ./script/models/forcad.py.
  # public_jury_ip:
  #   string, public address of scoreboard.
  readme_template: |
    # Welcome to yet another Attack-Defense CTF!

    ### Config for {{ team.name }}
    * Token for jury: `{{ team.token }}`
    * Vulnbox: `ssh {{ team.vulnbox_username }}@{{ team.vulnbox_ip }}`
    * Vulnbox password: `{{ team.vulnbox_password }}`
    * VPN clients for OpenVPN are located inside `vpn/` directory in this archive

    ### VPN network structure
    * Jury system (ForcAD): `10.10.10.10`
    * Vulnboxes: `10.{{ (config.teams | length) // 256 }}.{{ (config.teams | length) % 256 }}.2`
    * Network opens at `{{ config.game.start_time }}` using `{{ config.game.timezone }}` timezone!

    ### Jury config
    * Round time: `{{ forcad.game.round_time }} seconds`
    * Flag lifetime: `{{ forcad.game.flag_lifetime }} rounds`
    * Public scoreboard is available at `http://{{ public_jury_ip }}/`
    * Flag submission protocol is `ructf_http`

    Example of submitting flags via http using curl:
    ```
    curl -X PUT --data '["AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA="]' -H "X-Team-Token: deafbeef" http://10.10.10.10/flags
    ```
    Note that each request must not contain more than 100 flags.

    Attack data is available at `/api/client/attack_data/`.

    Example of fetching attack data:
    ```
    curl http://10.10.10.10/api/client/attack_data
    ```


    Good luck, have fun!

    Infrastructure by LeKSuS @ https://github.com/LeKSuS-04.
```
</details>

<details>
<summary>teams.yaml</summary>

```yaml
# List of teams
teams:
  # Each item contains information about team with following properties:
  # name:
  #   Name of the team to be displayed on the scoreboard
  - name: SuperKakers228
  
  - name: H4PPY D0G

  - name: Yet another CTF team

```
</details>

### Have questions?

If something is still unclear, you can dig into the code to get an idea of how values are parsed and what they are used for. Good starting points would be this 2 files:
* [script/models/loaded_config.py](https://github.com/LeKSuS-04/ad-infra/blob/master/script/models/loaded_config.py) - pydantic models of config with structure, types and validators.
* [script/tasks/other/load_config/__init__.py](https://github.com/LeKSuS-04/ad-infra/blob/master/script/tasks/other/load_config/__init__.py) - how the config is loaded.