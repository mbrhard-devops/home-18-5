# Домашнее задание к занятию 18.5 "`Работа с roles`" - `Маховский Виктор`

## Подготовка к выполнению

1. Установите molecule и его драйвера: `pip3 install "molecule molecule_docker molecule_podman`.
2. Выполните `docker pull aragast/netology:latest` —  это образ с podman, tox и несколькими пайтонами (3.7 и 3.9) внутри.

## Основная часть

Ваша цель — настроить тестирование ваших ролей. 

Задача — сделать сценарии тестирования для vector. 

Ожидаемый результат — все сценарии успешно проходят тестирование ролей.

### Molecule

1. Запустите  `molecule test -s ubuntu_xenial` (или с любым другим сценарием, не имеет значения) внутри корневой директории clickhouse-role, посмотрите на вывод команды. Данная команда может отработать с ошибками или не отработать вовсе, это нормально. Наша цель - посмотреть как другие в реальном мире используют молекулу И из чего может состоять сценарий тестирования.
2. Перейдите в каталог с ролью vector-role и создайте сценарий тестирования по умолчанию при помощи `molecule init scenario --driver-name docker`.
3. Добавьте несколько разных дистрибутивов (oraclelinux:8, ubuntu:latest) для инстансов и протестируйте роль, исправьте найденные ошибки, если они есть.
4. Добавьте несколько assert в verify.yml-файл для  проверки работоспособности vector-role (проверка, что конфиг валидный, проверка успешности запуска и др.). 
5. Запустите тестирование роли повторно и проверьте, что оно прошло успешно.
5. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.

### Ответ:

1. Сделал.
2. Сценарий тестирования при помощи `molecule init scenario --driver-name docker` у меня не заработал, так как в версии 26.x запуск с флагом `--driver-name docker` выдает ошибку. Запускал сценарий `molecule init scenario default`.
3. Я тестировал на ubuntu:22.04 и ubuntu:24.04.
4. Добавить assert проверки: директория, конфиг, systemd-файл, успешное выполнение.
5. Запустить тест, исправить ошибки, чистый вывод.

![Ansible-task 5-1](img/HW-18-5-1-1.png)

**Результат:** molecule test -s default


<details>
<summary>Результат: </summary>

```
WARNING  Driver docker does not provide a schema.
WARNING  Driver docker does not provide a schema.
INFO     default ➜ discovery: scenario test matrix: dependency, cleanup, destroy, syntax, create, prepare, converge, idempotence, side_effect, verify, cleanup, destroy
INFO     default ➜ prerun: Performing prerun with role_name_check=0...
INFO     default ➜ dependency: Executing
WARNING  default ➜ dependency: Missing roles requirements file: requirements.yml
WARNING  default ➜ dependency: Missing collections requirements file: collections.yml
WARNING  default ➜ dependency: Executed: 2 missing (Remove from test_sequence to suppress)
INFO     default ➜ cleanup: Executing
WARNING  default ➜ cleanup: Executed: Missing playbook (Remove from test_sequence to suppress)
INFO     default ➜ destroy: Executing
INFO     Sanity checks: 'docker'

PLAY [Destroy] *****************************************************************

TASK [Set async_dir for HOME env] **********************************************
ok: [localhost]

TASK [Destroy molecule instance(s)] ********************************************
changed: [localhost] => (item=vector-ubuntu-24)
changed: [localhost] => (item=vector-ubuntu-22)

TASK [Wait for instance(s) deletion to complete] *******************************
ok: [localhost] => (item=vector-ubuntu-24)
ok: [localhost] => (item=vector-ubuntu-22)

TASK [Delete docker networks(s)] ***********************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=3    changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Executed: Successful
INFO     default ➜ syntax: Executing

playbook: /home/user-test/netology/ansible/vector-role/tests/test.yml
INFO     default ➜ syntax: Executed: Successful
INFO     default ➜ create: Executing

PLAY [Create] ******************************************************************

TASK [Set async_dir for HOME env] **********************************************
ok: [localhost]

TASK [Log into a Docker registry] **********************************************
skipping: [localhost] => (item=(censored due to no_log)) 
skipping: [localhost] => (item=(censored due to no_log)) 
skipping: [localhost]

TASK [Check presence of custom Dockerfiles] ************************************
ok: [localhost] => (item=vector-ubuntu-24)
ok: [localhost] => (item=vector-ubuntu-22)

TASK [Create Dockerfiles from image names] *************************************
skipping: [localhost] => (item=vector-ubuntu-24) 
skipping: [localhost] => (item=vector-ubuntu-22) 
skipping: [localhost]

TASK [Synchronization the context] *********************************************
skipping: [localhost] => (item=vector-ubuntu-24) 
skipping: [localhost] => (item=vector-ubuntu-22) 
skipping: [localhost]

TASK [Discover local Docker images] ********************************************
ok: [localhost] => (item=unix://var/run/docker.sock)
ok: [localhost] => (item=unix://var/run/docker.sock)

TASK [Create docker network(s)] ************************************************
skipping: [localhost]

TASK [Build an Ansible compatible image (new)] *********************************
skipping: [localhost] => (item=molecule_local/geerlingguy/docker-ubuntu2404-ansible:latest) 
skipping: [localhost] => (item=molecule_local/geerlingguy/docker-ubuntu2204-ansible:latest) 
skipping: [localhost]

TASK [Determine the CMD directives] ********************************************
ok: [localhost] => (item=vector-ubuntu-24)
ok: [localhost] => (item=vector-ubuntu-22)

TASK [Create molecule instance(s)] *********************************************
changed: [localhost] => (item=vector-ubuntu-24)
changed: [localhost] => (item=vector-ubuntu-22)

TASK [Wait for instance(s) creation to complete] *******************************
FAILED - RETRYING: [localhost]: Wait for instance(s) creation to complete (300 retries left).
changed: [localhost] => (item=vector-ubuntu-24)
changed: [localhost] => (item=vector-ubuntu-22)

PLAY RECAP *********************************************************************
localhost                  : ok=6    changed=2    unreachable=0    failed=0    skipped=5    rescued=0    ignored=0

INFO     default ➜ create: Executed: Successful
INFO     default ➜ prepare: Executing

PLAY [Prepare] *****************************************************************

TASK [No-op] *******************************************************************
ok: [vector-ubuntu-22] => {
    "msg": "Ready"
}
ok: [vector-ubuntu-24] => {
    "msg": "Ready"
}

PLAY RECAP *********************************************************************
vector-ubuntu-22           : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
vector-ubuntu-24           : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ prepare: Executed: Successful
INFO     default ➜ converge: Executing

PLAY [Apply vector-role] *******************************************************

TASK [Gathering Facts] *********************************************************
ok: [vector-ubuntu-24]
ok: [vector-ubuntu-22]

TASK [../../ : Create vector directories] **************************************
changed: [vector-ubuntu-22] => (item=/opt/vector)
changed: [vector-ubuntu-24] => (item=/opt/vector)
changed: [vector-ubuntu-22] => (item=/var/lib/vector)
changed: [vector-ubuntu-24] => (item=/var/lib/vector)
changed: [vector-ubuntu-22] => (item=/etc/vector)
changed: [vector-ubuntu-24] => (item=/etc/vector)

TASK [../../ : Download Vector binary] *****************************************
changed: [vector-ubuntu-24]
changed: [vector-ubuntu-22]

TASK [../../ : Extract Vector binary] ******************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [../../ : Deploy Vector configuration] ************************************
changed: [vector-ubuntu-22]
changed: [vector-ubuntu-24]

TASK [../../ : Deploy systemd unit file] ***************************************
changed: [vector-ubuntu-22]
changed: [vector-ubuntu-24]

TASK [../../ : Ensure Vector service is in desired state] **********************
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: INJECT_FACTS_AS_VARS default to `True` is deprecated, top-level facts will not be auto injected after the change. This feature will be removed from ansible-core version 2.24.
Origin: /home/user-test/netology/ansible/vector-role/tasks/main.yml:54:7

52     daemon_reload: true
53   when: 
54     - ansible_service_mgr == "systemd"
         ^ column 7

Use `ansible_facts["fact_name"]` (no `ansible_` prefix) instead.

skipping: [vector-ubuntu-22]
skipping: [vector-ubuntu-24]

RUNNING HANDLER [../../ : Reload systemd] **************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

PLAY RECAP *********************************************************************
vector-ubuntu-22           : ok=7    changed=4    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
vector-ubuntu-24           : ok=7    changed=4    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ converge: Executed: Successful
INFO     default ➜ idempotence: Executing

PLAY [Apply vector-role] *******************************************************

TASK [Gathering Facts] *********************************************************
ok: [vector-ubuntu-24]
ok: [vector-ubuntu-22]

TASK [../../ : Create vector directories] **************************************
ok: [vector-ubuntu-22] => (item=/opt/vector)
ok: [vector-ubuntu-24] => (item=/opt/vector)
ok: [vector-ubuntu-22] => (item=/var/lib/vector)
ok: [vector-ubuntu-24] => (item=/var/lib/vector)
ok: [vector-ubuntu-22] => (item=/etc/vector)
ok: [vector-ubuntu-24] => (item=/etc/vector)

TASK [../../ : Download Vector binary] *****************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [../../ : Extract Vector binary] ******************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [../../ : Deploy Vector configuration] ************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [../../ : Deploy systemd unit file] ***************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [../../ : Ensure Vector service is in desired state] **********************
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: INJECT_FACTS_AS_VARS default to `True` is deprecated, top-level facts will not be auto injected after the change. This feature will be removed from ansible-core version 2.24.
Origin: /home/user-test/netology/ansible/vector-role/tasks/main.yml:54:7

52     daemon_reload: true
53   when: 
54     - ansible_service_mgr == "systemd"
         ^ column 7

Use `ansible_facts["fact_name"]` (no `ansible_` prefix) instead.

skipping: [vector-ubuntu-22]
skipping: [vector-ubuntu-24]

PLAY RECAP *********************************************************************
vector-ubuntu-22           : ok=6    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
vector-ubuntu-24           : ok=6    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ idempotence: Executed: Successful
INFO     default ➜ side_effect: Executing
WARNING  default ➜ side_effect: Executed: Missing playbook (Remove from test_sequence to suppress)
INFO     default ➜ verify: Executing

PLAY [Verify vector-role] ******************************************************

TASK [Gathering Facts] *********************************************************
ok: [vector-ubuntu-24]
ok: [vector-ubuntu-22]

TASK [Check config directory exists] *******************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [Check vector.yml config exists] ******************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [Check systemd unit file exists] ******************************************
ok: [vector-ubuntu-22]
ok: [vector-ubuntu-24]

TASK [Print success] ***********************************************************
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: INJECT_FACTS_AS_VARS default to `True` is deprecated, top-level facts will not be auto injected after the change. This feature will be removed from ansible-core version 2.24.
Origin: /home/user-test/netology/ansible/vector-role/molecule/default/verify.yml:27:14

25     - name: Print success
26       ansible.builtin.debug:
27         msg: "All checks passed for {{ ansible_distribution }} {{ ansible_distribution_version }}"
                ^ column 14

Use `ansible_facts["fact_name"]` (no `ansible_` prefix) instead.

ok: [vector-ubuntu-22] => {
    "msg": "All checks passed for Ubuntu 22.04"
}
ok: [vector-ubuntu-24] => {
    "msg": "All checks passed for Ubuntu 24.04"
}

PLAY RECAP *********************************************************************
vector-ubuntu-22           : ok=5    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
vector-ubuntu-24           : ok=5    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ verify: Executed: Successful
INFO     default ➜ cleanup: Executing
WARNING  default ➜ cleanup: Executed: Missing playbook (Remove from test_sequence to suppress)
INFO     default ➜ destroy: Executing

PLAY [Destroy] *****************************************************************

TASK [Set async_dir for HOME env] **********************************************
ok: [localhost]

TASK [Destroy molecule instance(s)] ********************************************
changed: [localhost] => (item=vector-ubuntu-24)
changed: [localhost] => (item=vector-ubuntu-22)

TASK [Wait for instance(s) deletion to complete] *******************************
FAILED - RETRYING: [localhost]: Wait for instance(s) deletion to complete (300 retries left).
changed: [localhost] => (item=vector-ubuntu-24)
changed: [localhost] => (item=vector-ubuntu-22)

TASK [Delete docker networks(s)] ***********************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=3    changed=2    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Executed: Successful
INFO     default ➜ scenario: Pruning extra files from scenario ephemeral directory
WARNING  Molecule executed 1 scenario (1 missing files)
```

</details>

![Ansible-task 5-2](img/HW-18-5-1-2.png)

---

### Tox

1. Добавьте в директорию с vector-role файлы из [директории](./example).
2. Запустите `docker run --privileged=True -v <path_to_repo>:/opt/vector-role -w /opt/vector-role -it aragast/netology:latest /bin/bash`, где path_to_repo — путь до корня репозитория с vector-role на вашей файловой системе.
3. Внутри контейнера выполните команду `tox`, посмотрите на вывод.
5. Создайте облегчённый сценарий для `molecule` с драйвером `molecule_podman`. Проверьте его на исполнимость.
6. Пропишите правильную команду в `tox.ini`, чтобы запускался облегчённый сценарий.
8. Запустите команду `tox`. Убедитесь, что всё отработало успешно.
9. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.

### Ответ:

Образ `aragast/netology:latest` использует Python 3.6 и устаревшие системные пакеты , видимо конфликтуют с современными зависимостями.

1. `tox.ini` — два testenv: `py312-molecule-docker`, `py312-molecule-podman`
2. `requirements.txt` — зависимости для (Python 3.9+).
3. `requirements.legacy.txt` — зависимости для (Python 3.6).
4. `molecule/default/` — полный сценарий с двумя платформами.
5. `molecule/podman/` — облегчённый сценарий для Podman.

**Результат:** molecule syntax -s podman

<details>
<summary>Результат: </summary>

```
(ansible-env) user-test@u25-test:~/netology/ansible/vector-role$ molecule syntax -s podman
WARNING  Driver podman does not provide a schema.
WARNING  Driver docker does not provide a schema.
INFO     podman ➜ discovery: scenario test matrix: syntax
INFO     podman ➜ prerun: Performing prerun with role_name_check=0...
INFO     podman ➜ syntax: Executing
INFO     Sanity checks: 'podman'

playbook: /home/user-test/netology/ansible/vector-role/tests/test.yml
INFO     podman ➜ syntax: Executed: Successful
INFO     Molecule executed 1 scenario (1 successful)
```

</details>


**Результат:** docker run --privileged=true -v $(pwd):/opt/vector-role -w /opt/vector-role \ -it aragast/netology:latest /bin/bash

<details>
<summary>Результат: </summary>

```
(ansible-env) user-test@u25-test:~/netology/ansible/vector-role$ docker run --privileged=true \
  -v $(pwd):/opt/vector-role \
  -w /opt/vector-role \
  -it aragast/netology:latest /bin/bash
Unable to find image 'aragast/netology:latest' locally
latest: Pulling from aragast/netology
3787740a304b: Pull complete 
14617a4d32c2: Pull complete 
6084c8fa3ce3: Pull complete 
cffe842942c7: Pull complete 
1e0b58337306: Pull complete 
8099be4bd6d4: Pull complete 
a887350ff6d8: Pull complete 
b868affa868e: Pull complete 
9167ab0cbb7e: Pull complete 
78316366859b: Pull complete 
907e71e165dd: Pull complete 
8ab90b51dc15: Pull complete 
6025d523ea47: Pull complete 
d984a1f47d62: Pull complete 
545277d80005: Pull complete 
f70d60810c69: Pull complete 
Digest: sha256:e44f93d3d9880123ac8170d01bd38ea1cd6c5174832b1782ce8f97f13e695ad5
Status: Downloaded newer image for aragast/netology:latest
[root@2624b5d79ea9 vector-role]# pip install -r requirements.txt
ERROR: Could not find a version that satisfies the requirement ansible-core>=2.14 (from versions: 0.0.1a1, 2.11.0b1, 2.11.0b2, 2.11.0b3, 2.11.0b4, 2.11.0rc1, 2.11.0rc2, 2.11.0, 2.11.1rc1, 2.11.1, 2.11.2rc1, 2.11.2, 2.11.3rc1, 2.11.3, 2.11.4rc1, 2.11.4, 2.11.5rc1, 2.11.5, 2.11.6rc1, 2.11.6, 2.11.7rc1, 2.11.7, 2.11.8rc1, 2.11.8, 2.11.9rc1, 2.11.9, 2.11.10rc1, 2.11.10, 2.11.11rc1, 2.11.11, 2.11.12rc1, 2.11.12)
ERROR: No matching distribution found for ansible-core>=2.14
[root@2624b5d79ea9 vector-role]# python3 -m pip install --upgrade pip setuptools wheel
Requirement already satisfied: pip in /usr/local/lib/python3.6/site-packages (21.3.1)
Requirement already satisfied: setuptools in /usr/local/lib/python3.6/site-packages (40.6.2)
Collecting setuptools
  Downloading setuptools-59.6.0-py3-none-any.whl (952 kB)
     |████████████████████████████████| 952 kB 3.0 MB/s            
Collecting wheel
  Downloading wheel-0.37.1-py2.py3-none-any.whl (35 kB)
Installing collected packages: wheel, setuptools
  Attempting uninstall: setuptools
    Found existing installation: setuptools 40.6.2
    Uninstalling setuptools-40.6.2:
      Successfully uninstalled setuptools-40.6.2
Successfully installed setuptools-59.6.0 wheel-0.37.1
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager. It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv
[root@2624b5d79ea9 vector-role]# pip install -r requirements.txt
ERROR: Could not find a version that satisfies the requirement ansible-core>=2.14 (from versions: 0.0.1a1, 2.11.0b1, 2.11.0b2, 2.11.0b3, 2.11.0b4, 2.11.0rc1, 2.11.0rc2, 2.11.0, 2.11.1rc1, 2.11.1, 2.11.2rc1, 2.11.2, 2.11.3rc1, 2.11.3, 2.11.4rc1, 2.11.4, 2.11.5rc1, 2.11.5, 2.11.6rc1, 2.11.6, 2.11.7rc1, 2.11.7, 2.11.8rc1, 2.11.8, 2.11.9rc1, 2.11.9, 2.11.10rc1, 2.11.10, 2.11.11rc1, 2.11.11, 2.11.12rc1, 2.11.12)
ERROR: No matching distribution found for ansible-core>=2.14
```

</details>


**Ссылка на репозиторий:**
```
https://github.com/mbrhard-devops/vector-role
```

После выполнения у вас должно получится два сценария molecule и один tox.ini файл в репозитории. Не забудьте указать в ответе теги решений Tox и Molecule заданий. В качестве решения пришлите ссылку на  ваш репозиторий и скриншоты этапов выполнения задания. 

## Необязательная часть

1. Проделайте схожие манипуляции для создания роли LightHouse.
2. Создайте сценарий внутри любой из своих ролей, который умеет поднимать весь стек при помощи всех ролей.
3. Убедитесь в работоспособности своего стека. Создайте отдельный verify.yml, который будет проверять работоспособность интеграции всех инструментов между ними.
4. Выложите свои roles в репозитории.

В качестве решения пришлите ссылки и скриншоты этапов выполнения задания.

---

### Как оформить решение задания

Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.

---

