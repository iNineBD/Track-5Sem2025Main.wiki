<span id="-objective">

## 🎯 Objective

This documentation describes the structure of the Continuous Integration (CI) process in the Frontend and Backend of the Track project. The configured pipeline uses GitHub Actions and aims to ensure the quality of the code of each base, run automated tests, build the application and send it for analysis in SonarCloud.

<br>

## 🧩 Summary

🎯 <a href="#-objective">Objective</a>

<details>
<summary> 🖥️ <a href="#frontend">FRONTEND</a></summary>

  - ⚙️ <a href="#%EF%B8%8F-ci-structure---frontend">CI Structure - Frontend</a> 
  - 🔍 <a href="#-workflows---frontend">Workflows - Frontend</a>
  - 📋 <a href="#-before-developing-clone-and-configurations---frontend">Before developing, clone and configurations - Frontend</a>
  - ✅ <a href="#-considerations---frontend">Considerations - Frontend</a>
</details>

<details>
<summary> 🧰 <a href="#backend">BACKEND</a></summary>

  - ⚙️ <a href="#%EF%B8%8F-ci-structure---backend">CI Structure - Backend</a>
  - 🔍 <a href="#-workflows---backend">Workflows - Backend</a>
  - 📋 <a href="#-before-developing-clone-and-configurations---backend">Before developing, clone and configurations - Backend</a>
  - ✅ <a href="#-considerations---backend">Considerations - Backend</a>
</details>

<details>
<summary> 📊 <a href="#etl">ETL</a></summary>

  - ⚙️ <a href="#%EF%B8%8F-ci-structure---etl">CI Structure - ETL</a> 
  - 🔍 <a href="#-workflows---etl">Workflows - ETL</a> 
  - 📋 <a href="#-before-developing-clone-and-configurations---etl">Before developing, clone and configurations - ETL</a>
  - ✅ <a href="#-considerations---etl">Considerations - ETL</a>
</details>

🎯 <a href="#-considerations---ci---workflows">Considerations - CI Workflows</a>

<br>

<span id="frontend">

---
# <div align="center">FRONTEND</div>
---

<br>

<span id="ci-structure-frontend">

## ⚙️ CI Structure - Frontend
The CI structure on the frontend consists only of the `main.yml workflows, which will perform a series of checks on the modified and committed code before uploading it to github and other automated moto tools.

It will start by validating the code with ESLint to assess the structure of identities, syntax and conventions that correspond to the language used, it will run unit tests with code coverage, this data will then be sent to SonarCloud, and it will run integration tests on the components. If it's just a push in a white label development, it will finish by sending the data to SonarCloud. If it's a PR, it will run the deployment job, performing a pull on the remote host where the project is concentrated and then deploying it.

The workflows uses:

- **Node.js 18.x**
- **NPM for dependencies**
- **ESLint + prettier**
- **Automated unit-tests**
- **Automated integration-tests**
- **SonarCloud Coverage**
- **Deploy Code Cloud**

<br>

<span id="-workflows---frontend">

## 🔍 Workflows - Frontend

Below is the Continuous Integration (CI) workflows used in the frontend, explaining how it works:

<details>
<summary><h3> main.yml — Build, Test and Sonar Analysis </h3></summary>

```yml
name: Build, Test and Sonar Analysis

on:
  push:
    branches: ["**"] # Executa em qualquer push
  pull_request:
    branches: ["**"] # Executa em qualquer PR

jobs:
  lint-and-build:
    name: Lint and Build Application
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # important for SonarQube PR analysis

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18.x

      - name: Cache npm dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run Prettier check
        run: npm run prettier:check

      - name: Build application
        run: npm run build

  unit-tests-coverage:
    name: Unit Tests with Coverage
    runs-on: ubuntu-latest
    needs: lint-and-build # Garante que os testes só rodem após linting e build
    strategy:
      matrix:
        node-version: [18.x]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # importante para análise de PR do SonarQube

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18.x

      - name: Cache npm dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npm run test:coverage

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/lcov.info

  integration-tests: # Novo job para testes de integração
    name: Integration Tests
    runs-on: ubuntu-latest
    needs: unit-tests-coverage # Garante que os testes de integração rodem após os testes unitários
    strategy:
      matrix:
        node-version: [18.x]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # importante para análise de PR do SonarQube

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18.x

      - name: Cache npm dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Install dependencies
        run: npm ci

      - name: Run integration tests
        # Comando configurado no package.json: "test:integration": "vitest run --dir tests/integration"
        run: npm run test:integration

  sonarqube-cloud:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: integration-tests

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage
          path: coverage

      - name: Run SonarCloud scan
        uses: SonarSource/sonarqube-scan-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=iNineBD_Track-5Sem2025Front
            -Dsonar.organization=ininetrack
            -Dsonar.projectName=Track-5Sem2025Front
            -Dsonar.projectVersion=1.0
            -Dsonar.sources=.
            -Dsonar.sourceEncoding=UTF-8
            -Dsonar.exclusions=**/*.spec.ts,**/*.test.ts,**/node_modules/**
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
            -Dsonar.host.url=https://sonarcloud.io
            -Dsonar.pullrequest.key=${{ github.event.pull_request.number }}
            -Dsonar.pullrequest.branch=${{ github.head_ref }}
            -Dsonar.pullrequest.base=${{ github.base_ref }}
            -Dsonar.verbose=true

  sonarqube-selfhosted:
    name: SonarQube Self-hosted Analysis
    runs-on: ubuntu-latest
    needs: integration-tests

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage
          path: coverage

      - name: Set up Java 17 for SonarScanner
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: 17

      - name: Run SonarQube Scanner (Self-hosted)
        uses: sonarsource/sonarqube-scan-action@v2
        with:
          args: >
            -Dsonar.projectKey=Track-5Sem2025Front
            -Dsonar.sources=.
            -Dsonar.host.url=http://144.22.212.19:9001
            -Dsonar.login=${{ secrets.SONAR2_TOKEN }}
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info

  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: [integration-tests] # Garante que o deploy só ocorra após a execução dos testes de integração
    # PS e PR apenas para branches 'sprint-*' e 'main'.
    if: |
      github.event_name == 'push' && github.ref == 'refs/heads/main' ||
      github.event_name == 'pull_request' && github.base_ref == 'main' ||
      github.event_name == 'push' && startsWith(github.ref, 'refs/heads/sprint-') ||
      github.event_name == 'pull_request' && startsWith(github.base_ref, 'sprint-')
    steps:
      - name: Checkout code
        uses: actions/checkout@v4 # Necessário para que o runner tenha o contexto do repositório

      - name: Configure SSH # Configura o agente SSH para usar sua chave privada
        uses: webfactory/ssh-agent@v0.5.3
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add Remote Server to Known Hosts # Adiciona a impressão digital do seu servidor SSH ao arquivo known_hosts, isso evita prompts de segurança na primeira conexão SSH
        run: |
          ssh-keyscan -H ${{ secrets.SERVER_HOST }} >> ~/.ssh/known_hosts

      - name: Git Pull on Remote Server # Inicia a conexão SSH com a sua máquina virtual na nuvem.
        run: |
          ssh ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_HOST }} << EOF
            cd /app/Track-5Sem2025FRONT
            git fetch origin
            if git checkout "${{ github.ref_name }}"; then
              echo "Checkout para a branch ${{ github.ref_name }} realizado com sucesso."
            else
              echo "A branch ${{ github.ref_name }} não existe localmente. Criando e fazendo checkout dela a partir de origin."
              git checkout -b "${{ github.ref_name }}" "origin/${{ github.ref_name }}"
            fi
            echo "Executando git pull origin ${{ github.ref_name }}..."
            git pull origin "${{ github.ref_name }}"
            echo "Deploy concluído para a branch ${{ github.ref_name }} na VM."
          EOF
```
</details>

| Job | Job Name | Event (`on`) | Needs | Executed Steps |
|-----|-----|-----|-----|-----|
| lint-and-build | Lint and Build Application | All Branches ** | - | Checkout Repository, Setup Node, Install project dependences, Run ESlint and Prettier, Build project |
| unit-tests-coverage | Unit Tests with Coverage | All Branches ** | lint-and-build | Checkout Repository, Setup Node, Install project dependences, Run test:coverage for unit test, Upload on share folder the coverage report |
| integration-tests | Integration Tests | All Branches ** | unit-tests-coverage | Checkout Repository, Setup Node, Install project dependences, Run test:integration |
| sonarqube-cloud| SonarCloud Analysis | All Branches ** |  integration-tests | Checkout Repository, Download share folder with coverage, Run Sonar Scan and send informations to SonarCloud repository |
|  deploy | Deploy | Only for PR on Sprint-* and Main | integration-tests | Check if is PR to Main or to Sprint-*, Checkout Repository, SSH Configure, Make git pull on cloud repository and tag the branch |

![image](https://github.com/user-attachments/assets/fe5f799c-799f-497f-bb13-93a917b5d215)

<br>

<span id="-workflow-summary---frontend">

### 📋 **Before developing, clone and configurations - Frontend**
Before you start developing code and commits, you need to set some parameters in the repository after the clone.

Clone this repository using the following commands:
```bash
git clone https://github.com/your-repo/Track-5Sem2025Front.git

cd Track-5Sem2025Front
```

Install the project dependencies with the command:
```bash
npm install
```

Activate the git commit standardization, file `.pre-commit-config.yaml`, follow with the commands:

```bash
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit.sample.old

pre-commit install --hook-type commit-msg --hook-type pre-commit
```

Therefore, every commit should have the format `TRK-XXX - feat|fix|release|hotfix: Message`. As described in the [Commit Pattern](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Design-Patterns#-commit-pattern)

Others commands necessaries you can show on [README Track-5Sem2025Front](https://github.com/iNineBD/Track-5Sem2025Front/blob/main/README.md)

<br>

<span id="-considerations---frontend">

## ✅ Considerations - Frontend
As soon as a push is made, the developer should check the corresponding Action page in the repository, where the action will show the execution sequence in case of success or failures for correction.

![image](https://github.com/user-attachments/assets/6ce68c97-b6c1-4392-9638-28234e8727d1)

In case, the event of a failure, an e-mail from github will be sent to the developer

![image](https://github.com/user-attachments/assets/42fc5401-e083-4564-84fa-b95a8d0df21b)

<br>

<a href="#-summary">Go top</a>

<br>

<span id="backend">

---
# <div align="center">BACKEND</div>
---

<br>

<span id="ci-structure-backend">

## ⚙️ CI Structure - Backend
The CI structure on the backend consists only of the `main.yml` workflow, which will perform a series of checks on the modified and committed code before uploading it to GitHub and other automated tools.

It will start by validating the code with GolangCI-Lint to assess the structure of identities, syntax, and conventions that correspond to the language used. It will then run unit tests with code coverage, and this data will be sent to SonarCloud. After that, it will run integration tests on the components. If it's just a push in a white label development, it will finish by sending the data to SonarCloud. If it's a PR, it will run the deployment job, performing a pull on the remote host where the project is concentrated and then deploying it.

The workflow uses:

- **Go 1.22.1**
- **Go Modules for dependencies**
- **GolangCI-Lint**
- **Automated unit-tests**
- **Automated integration-tests**
- **SonarCloud Coverage**
- **Deploy Code Cloud**

<br>

<span id="-workflows---backend">

## 🔍 Workflows - Backend

Below is the Continuous Integration (CI) workflow used in the backend, explaining how it works:

<details>
<summary><h3> main.yml — Build, Test, Sonar Analysis and Deploy </h3></summary>

```yml
name: Build, Test, SonarAnalysis and Deploy

on:
  push:
    branches: ["**"] # Executa em qualquer push
  pull_request:
    branches: ["**"] # Executa em qualquer PR

jobs:
  lint-and-build:
    name: GolangCI-Lint and Build
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0       

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22.1'
          cache: true # Habilita o cache de módulos Go
          cache-dependency-path: src/go.sum

      - name: Download Go dependencies
        working-directory: src
        run: |
          if [ ! -f go.sum ]; then
            go mod tidy
          fi
          go mod download

      - name: Install GolangCI-Lint
        run: |
          curl -sSfL [https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh](https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh) | sh -s -- -b $(go env GOPATH)/bin v1.64.8
          echo "$(go env GOPATH)/bin" >> $GITHUB_PATH

      - name: Format code with gofmt
        working-directory: src
        run: go fmt ./...

      - name: Ensure Go Modules
        working-directory: src
        run: go mod tidy -v

      - name: Run GolangCI-Lint
        working-directory: src
        run: golangci-lint run ./...

      - name: Build application
        working-directory: src
        run: go build -v ./...

  unit-tests:
    name: Unit Tests and Coverage
    runs-on: ubuntu-latest
    needs: lint-and-build # Garante que os testes só rodem após linting e build

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.22.1'
          cache: true # Habilita o cache de módulos Go
          cache-dependency-path: src/go.sum

      - name: Download Go dependencies
        working-directory: src
        run: |
          if [ ! -f go.sum ]; then
            go mod tidy
          fi
          go mod download

      - name: Create .env file
        working-directory: src
        run: |
          echo "DB_USER=${{ secrets.DB_USER }}" > ../.env
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> ../.env
          echo "DB_HOST=${{ secrets.DB_HOST }}" >> ../.env
          echo "DB_PORT=${{ secrets.DB_PORT }}" >> ../.env
          echo "DB_NAME=${{ secrets.DB_NAME }}" >> ../.env
          echo "DB_SCHEMA=${{ secrets.DB_SCHEMA }}" >> ../.env

      - name: Create .env file in service
        working-directory: src/pkg/service
        run: |
          echo "DB_USER=${{ secrets.DB_USER }}" > .env
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> .env
          echo "DB_HOST=${{ secrets.DB_HOST }}" >> .env
          echo "DB_PORT=${{ secrets.DB_PORT }}" >> .env
          echo "DB_NAME=${{ secrets.DB_NAME }}" >> .env
          echo "DB_SCHEMA=${{ secrets.DB_SCHEMA }}" >> .env

      - name: Verify .env file (debug)
        working-directory: src
        run: |
          ls -la ../
          cat ../.env

      - name: Run tests with coverage and generate reports
        working-directory: src
        run: |
          EXCLUDE_DIRS="dto models docs"
          PACKAGES=$(go list ./... | grep -Ev "$(echo $EXCLUDE_DIRS | sed 's/ /|/g')")
          go test $PACKAGES \
            -coverprofile=coverage.out \
            -covermode=atomic \
            -coverpkg=./... \
            -vet=off

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: src/coverage.out

  integration-tests: # NOVO JOB PARA TESTES DE INTEGRAÇÃO
    name: Integration Tests
    runs-on: ubuntu-latest
    needs: unit-tests # Depende dos testes unitários

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22.1'
          cache: true # Habilita o cache de módulos Go
          cache-dependency-path: src/go.sum

      - name: Download Go dependencies
        working-directory: src
        run: |
          if [ ! -f go.sum ]; then
            go mod tidy
          fi
          go mod download

      - name: Create .env file (root) for integration tests
        working-directory: src
        run: |
          echo "DB_USER=${{ secrets.DB_USER }}" > ../.env
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> ../.env
          echo "DB_HOST=${{ secrets.DB_HOST }}" >> ../.env
          echo "DB_PORT=${{ secrets.DB_PORT }}" >> ../.env
          echo "DB_NAME=${{ secrets.DB_NAME }}" >> ../.env
          echo "DB_SCHEMA=${{ secrets.DB_SCHEMA }}" >> ../.env

      - name: Create .env file in service for integration tests
        working-directory: src/pkg/service
        run: |
          echo "DB_USER=${{ secrets.DB_USER }}" > .env
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> .env
          echo "DB_HOST=${{ secrets.DB_HOST }}" >> .env
          echo "DB_PORT=${{ secrets.DB_PORT }}" >> .env
          echo "DB_NAME=${{ secrets.DB_NAME }}" >> .env
          echo "DB_SCHEMA=${{ secrets.DB_SCHEMA }}" >> .env

      - name: Run integration tests
        working-directory: src
        run: |
          go test -v -tags=integration ./...

  sonarcloud-analysis:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: integration-tests

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22.1'
          cache: true # Habilita o cache de módulos Go
          cache-dependency-path: src/go.sum

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: src

      - name: SonarCloud Analysis
        uses: SonarSource/sonarqube-scan-action@v5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=iNineBD_Track-5Sem2025Server
            -Dsonar.organization=ininetrack
            -Dsonar.projectName=Track-5Sem2025Server
            -Dsonar.projectVersion=1.0
            -Dsonar.sources=src
            -Dsonar.sourceEncoding=UTF-8
            -Dsonar.exclusions=**/*_test.go,**/models/**,**/dto/**,**/docs/**
            -Dsonar.coverage.exclusions=**/*_test.go,**/models/**,**/dto/**,**/docs/**
            -Dsonar.go.coverage.reportPaths=src/coverage.out
            -Dsonar.host.url=[https://sonarcloud.io](https://sonarcloud.io)
            -Dsonar.pullrequest.key=${{ github.event.pull_request.number }}
            -Dsonar.pullrequest.branch=${{ github.head_ref }}
            -Dsonar.pullrequest.base=${{ github.base_ref }}
            -Dsonar.verbose=true

  sonarqube-selfhosted:
    name: SonarQube Self-hosted Analysis
    runs-on: ubuntu-latest
    needs: integration-tests
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22.1'
          cache: true # Habilita o cache de módulos Go
          cache-dependency-path: src/go.sum

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: src

      - name: SonarQube Analysis (Docker Remote)
        uses: SonarSource/sonarqube-scan-action@v5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR2_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=Track-5Sem2025Server
            -Dsonar.sources=src
            -Dsonar.host.url=[http://144.22.212.19:9001](http://144.22.212.19:9001)
            -Dsonar.token=${{ secrets.SONAR2_TOKEN }}
            -Dsonar.go.coverage.reportPaths=src/coverage.out
            -Dsonar.verbose=true

  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: [sonarcloud-analysis, sonarqube-selfhosted] # Garante que o deploy só ocorra após a execução do SonarCloud e SonarQube
    if: |
      github.event_name == 'push' && github.ref == 'refs/heads/main' ||
      github.event_name == 'pull_request' && github.base_ref == 'main' ||
      github.event_name == 'push' && startsWith(github.ref, 'refs/heads/sprint-') ||
      github.event_name == 'pull_request' && startsWith(github.base_ref, 'sprint-')
    steps:
      - name: Checkout code
        uses: actions/checkout@v4 # Necessário para que o runner tenha o contexto do repositório

      - name: Configure SSH # Configura o agente SSH para usar sua chave privada
        uses: webfactory/ssh-agent@v0.5.3
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add Remote Server to Known Hosts # Adiciona a impressão digital do seu servidor SSH ao arquivo known_hosts, isso evita prompts de segurança na primeira conexão SSH
        run: |
          ssh-keyscan -H ${{ secrets.SERVER_HOST }} >> ~/.ssh/known_hosts

      - name: Git Pull on Remote Server # Inicia a conexão SSH com a sua máquina virtual na nuvem.
        run: |
          ssh ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_HOST }} << EOF
            cd /app/Track-5Sem2025SERVER
            git fetch origin
            if git checkout "${{ github.ref_name }}"; then
              echo "Checkout para a branch ${{ github.ref_name }} realizado com sucesso."
            else
              echo "A branch ${{ github.ref_name }} não existe localmente. Criando e fazendo checkout dela a partir de origin."
              git checkout -b "${{ github.ref_name }}" "origin/${{ github.ref_name }}"
            fi
            echo "Executando git pull origin ${{ github.ref_name }}..."
            git pull origin "${{ github.ref_name }}"
            echo "Deploy concluído para a branch ${{ github.ref_name }} na VM."
          EOF
```
</details>

| Job | Job Name | Event (`on`) | Needs | Executed Steps |
|-----|-----|-----|-----|-----|
| lint-and-build | GolangCI-Lint and Build | All Branches ** | - | Checkout Repository, Set up Go, Download Go dependencies, Install GolangCI-Lint, Format code with gofmt, Ensure Go Modules, Run GolangCI-Lint, Build application |
| unit-tests | Unit Tests and Coverage | All Branches ** | lint-and-build | Checkout Repository, Set up Go, Download Go dependencies, Create .env files, Run tests with coverage and generate reports, Upload coverage report |
| integration-tests | Integration Tests | All Branches ** | unit-tests | Checkout Repository, Set up Go, Download Go dependencies, Create .env files for integration tests, Run integration tests |
| sonarcloud-analysis | SonarCloud Analysis | All Branches ** | integration-tests | Checkout Repository, Set up Go, Download coverage report, Run SonarCloud scan and send information to SonarCloud repository |
| sonarqube-selfhosted | SonarQube Self-hosted Analysis | All Branches ** | integration-tests | Checkout Repository, Set up Go, Download coverage report, Run SonarQube Scanner (Self-hosted) |
| deploy | Deploy | Only for PR on Sprint-* and Main | sonarcloud-analysis, sonarqube-selfhosted | Check if is PR to Main or to Sprint-*, Checkout Repository, SSH Configure, Make git pull on cloud repository and tag the branch |

![image](https://github.com/user-attachments/assets/4df83656-7f7d-454e-b248-23207117327b)

<br>

<span id="-workflow-summary---backend">

### 📋 **Before developing, clone and configurations - Backend**

Before you start developing code and commits, you need to set some parameters in the repository after the clone.

Clone this repository using the following commands:

```bash
git clone [https://github.com/ininetrack/Track-5Sem2025Server.git](https://github.com/ininetrack/Track-5Sem2025Server.git)

cd Track-5Sem2025Server/src
```

Install the project dependencies with the command:

```bash
go mod tidy
```

Activate the git commit standardization, file `.pre-commit-config.yaml`, follow with the commands:

```bash
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit.sample.old

pre-commit install --hook-type commit-msg --hook-type pre-commit
```

Therefore, every commit should have the format `TRK-XXX - feat|fix|release|hotfix: Message`. As described in the [Commit Pattern](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Design-Patterns#-commit-pattern).

You also need to configure your `.env` file with the database and email information:

```env
DB_USER=user-database
DB_PASSWORD=password-database
DB_HOST=host-database
DB_PORT=port-database
DB_NAME=name-database
DB_SCHEMA=schema-database
EMAIL_HOST=email-host
EMAIL_PORT=email-port
EMAIL_HOST_USERNAME=email-host-user
EMAIL_HOST_PASSWORD=email-host-password
EMAIL_HOST_FROM=email-host-from
```

Others commands necessary you can show on [README Track-5Sem2025Server](https://github.com/iNineBD/Track-5Sem2025Server/blob/main/README.md)

<br>

<span id="-considerations---backend">

## ✅ Considerations - Backend

As soon as a push is made, the developer should check the corresponding Action page in the repository, where the action will show the execution sequence in case of success or failures for correction.

![image](https://github.com/user-attachments/assets/a265f008-4f1c-457e-97c1-a5235d14e3f0)

In case, the event of a failure, an e-mail from github will be sent to the developer

![image](https://github.com/user-attachments/assets/42fc5401-e083-4564-84fa-b95a8d0df21b)

<br>

<a href="#-summary">Go top</a>

<br>

<span id="etl">

---
# <div align="center">ETL</div>
---

<br>

<span id="ci-structure---etl">

## ⚙️ CI Structure - ETL
The CI structure on the ETL consists only of the `main.yml` workflow, which will perform a series of checks on the modified and committed code before uploading it to GitHub and other automated tools.

It will start by validating the code with Flake8 to assess the structure of identities, syntax, and conventions that correspond to the language used. It will then run unit tests with code coverage, and this data will be sent to SonarCloud and SonarQube (self-hosted). If it's just a push in a white label development, it will finish by sending the data to SonarCloud and SonarQube. If it's a PR, it will run the deployment job, performing a pull on the remote host where the project is concentrated and then deploying it.

The workflow uses:

- **Python 3.10**
- **pip for dependencies**
- **Flake8**
- **Automated unit-tests**
- **SonarCloud Coverage**
- **SonarQube Coverage**
- **Deploy Code Cloud**

<br>

<span id="-workflows---etl">

## 🔍 Workflows - ETL

Below is the Continuous Integration (CI) workflow used in the ETL, explaining how it works:

<details>
<summary><h3> main.yml — Build, Test & Coverage to SonarCloud and SonarQube </h3></summary>

```yml
name: Python CI - Test & Coverage to SonarCloud and SonarQube

on:
  push:
    branches: ["**"] # Executa em qualquer push
  pull_request:
    branches: ["**"] # Executa em qualquer PR

jobs:
  build_and_lint:
    name: Build, Install Dependencies & Flake8 Check
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.10"
          cache: "pip" # Ativa o cache de dependências

      - name: Install dependencies
        run: |
          python -m venv .venv
          . .venv/bin/activate
          pip install --upgrade pip setuptools wheel
          pip install -r requirements.txt
          pip install flake8 pytest pytest-cov

      - name: Run Flake8 checks
        # O Flake8 por padrão busca o setup.cfg na raiz do projeto.
        run: |
          source .venv/bin/activate
          flake8 etl_taiga/ --exclude=.venv --config=setup.cfg

  unit_tests:
    name: Unit Tests with Coverage
    runs-on: ubuntu-latest
    needs: build_and_lint # Agora depende da job que também fez o lint

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.10"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m venv .venv
          source .venv/bin/activate
          pip install --upgrade pip setuptools wheel
          pip install -r requirements.txt
          pip install pytest pytest-cov  

      - name: Run tests with coverage
        run: |
          source .venv/bin/activate
          pytest etl_taiga/tests --cov=etl_taiga --cov-report=xml:coverage.xml --cov-report=term

      - name: Ensure coverage.xml exists
        run: |
          if [ ! -f coverage.xml ]; then
            echo "coverage.xml not found!"
            exit 1
          fi

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml

  sonarcloud:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: unit_tests # Depende de unit_tests para ter o coverage.xml
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: .

      - name: SonarCloud Scan
        uses: SonarSource/sonarqube-scan-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=iNineBD_Track-5Sem2025ETL
            -Dsonar.organization=ininetrack
            -Dsonar.projectName=Track-5Sem2025ETL
            -Dsonar.sources=etl_taiga
            -Dsonar.sourceEncoding=UTF-8
            -Dsonar.python.coverage.reportPaths=coverage.xml
            -Dsonar.exclusions=etl_taiga/tests/**
            -Dsonar.host.url=[https://sonarcloud.io](https://sonarcloud.io)
            -Dsonar.verbose=true

  sonarqube:
    name: SonarQube (Self-Hosted)
    runs-on: ubuntu-latest
    needs: unit_tests # Depende de unit_tests para ter o coverage.xml
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: .

      - name: SonarQube Scan (Self-hosted)
        uses: SonarSource/sonarqube-scan-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR2_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=Track-5Sem2025ETL
            -Dsonar.projectName=Track-5Sem2025ETL
            -Dsonar.sources=etl_taiga
            -Dsonar.sourceEncoding=UTF-8
            -Dsonar.python.coverage.reportPaths=coverage.xml
            -Dsonar.exclusions=etl_taiga/tests/**
            -Dsonar.host.url=[http://144.22.212.19:9001](http://144.22.212.19:9001)
            -Dsonar.verbose=true

  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    needs: [sonarqube, sonarcloud]
    # PS e PR apenas para branches 'sprint-*' e 'main'.
    if: |
      github.event_name == 'push' && github.ref == 'refs/heads/main' ||
      github.event_name == 'pull_request' && github.base_ref == 'main' ||
      github.event_name == 'push' && startsWith(github.ref, 'refs/heads/sprint-') ||
      github.event_name == 'pull_request' && startsWith(github.base_ref, 'sprint-')

    steps:
      - name: Checkout code
        uses: actions/checkout@v4 # Necessário para que o runner tenha o contexto do repositório

      - name: Configure SSH # Configura o agente SSH para usar sua chave privada
        uses: webfactory/ssh-agent@v0.5.3
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Add Remote Server to Known Hosts # Adiciona a impressão digital do seu servidor SSH ao arquivo known_hosts, isso evita prompts de segurança na primeira conexão SSH
        run: |
          ssh-keyscan -H ${{ secrets.SERVER_HOST }} >> ~/.ssh/known_hosts

      - name: Git Pull on Remote Server # Inicia a conexão SSH com a sua máquina virtual na nuvem.
        run: |
          TARGET_BRANCH="${{ github.ref_name }}"
          ssh ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_HOST }} << EOF
            cd /app/Track-5Sem2025ETL
            git fetch origin
            if git checkout "${{ github.ref_name }}"; then
              echo "Checkout para a branch ${{ github.ref_name }} realizado com sucesso."
            else
              echo "A branch ${{ github.ref_name }} não existe localmente. Criando e fazendo checkout dela a partir de origin."
              git checkout -b "${{ github.ref_name }}" "origin/${{ github.ref_name }}"
            fi
            echo "Executando git pull origin ${{ github.ref_name }}..."
            git pull origin "${{ github.ref_name }}"
            echo "Deploy concluído para a branch ${{ github.ref_name }} na VM."
          EOF
```

</details>

| Job | Job Name | Event (`on`) | Needs | Executed Steps |
|-----|-----|-----|-----|-----|
| build_and_lint | Build, Install Dependencies & Flake8 Check | All Branches ** | - | Checkout code, Set up Python, Install dependencies, Run Flake8 checks |
| unit_tests | Unit Tests with Coverage | All Branches ** | build_and_lint | Checkout code, Set up Python, Install dependencies, Run tests with coverage, Ensure coverage.xml exists, Upload coverage report |
| sonarcloud | SonarCloud Analysis | All Branches ** | unit_tests | Checkout code, Download coverage report, SonarCloud Scan |
| sonarqube | SonarQube (Self-Hosted) | All Branches ** | unit_tests | Checkout code, Download coverage report, SonarQube Scan (Self-hosted) |
| deploy | Deploy | Only for PR on Sprint-* and Main | sonarqube, sonarcloud | Checkout code, Configure SSH, Add Remote Server to Known Hosts, Git Pull on Remote Server |

![image](https://github.com/user-attachments/assets/8faec6b2-c533-49d3-af65-530a9dae41f2)

<br>

<span id="-workflow-summary---etl">

### 📋 **Before developing, clone and configurations - ETL**

Before you start developing code and commits, you need to set some parameters in the repository after the clone.

Clone this repository using the following commands:

```bash
git clone [https://github.com/your-repo/Track-5Sem2025ETL.git](https://github.com/your-repo/Track-5Sem2025ETL.git)

cd Track-5Sem2025ETL
```

Install the project dependencies with the command:

```bash
pip install -r requirements.txt
```

Activate the git commit standardization, file `.pre-commit-config.yaml`, follow with the commands:

```bash
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit.sample.old

pre-commit install --hook-type commit-msg --hook-type pre-commi
```

Therefore, every commit should have the format `TRK-XXX - feat|fix|release|hotfix: Message`. As described in the [Commit Pattern](https://github.com/iNineBD/Track-5Sem2025Main/wiki/Design-Patterns#-commit-pattern)

You also need to configure your `.env` file with the database and API credentials:

```bash
DB_HOST=localhost
DB_DATABASE=projeto_tarefas
DB_SCHEMA=public
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=senha123

TAIGA_HOST=[https://taiga.example.com](https://taiga.example.com)
TAIGA_USER=taiga_admin
TAIGA_PASSWORD=taiga_pass
TAIGA_MEMBER=eduardo_f_paula

JIRA_HOST=[https://jira.example.com](https://jira.example.com)
JIRA_USER=eduardo.jira
JIRA_TOKEN=jiraToken123abcXYZ456

EMAIL_EDUARDO=eduardo.fariasp@example.com
EMAIL_ANA=ana.silva@example.com
EMAIL_LUCAS=lucas.rocha@example.com
EMAIL_ANDRE=andre.martins@example.com
EMAIL_ALI=ali.khan@example.com
EMAIL_ALITA=alita.garcia@example.com
EMAIL_WILLIAM=william.souza@example.com
```

Others commands necessaries you can show on [README Track-5Sem2025ETL](https://github.com/iNineBD/Track-5Sem2025ETL/blob/main/README.md)

<br>

<span id="-considerations---etl">

## ✅ Considerations - ETL

As soon as a push is made, the developer should check the corresponding Action page in the repository, where the action will show the execution sequence in case of success or failures for correction.

![image](https://github.com/user-attachments/assets/50a49b3d-049e-4d98-8307-d94b2cd7a710)

In case, the event of a failure, an e-mail from github will be sent to the developer

![image](https://github.com/user-attachments/assets/42fc5401-e083-4564-84fa-b95a8d0df21b)

<br> 

<a href="#-summary">Go top</a>

<br>

<span id="-considerations---ci---workflows">

---
# <div align="center">🎯 Considerations - CI Workflows</div>
---

<br>

## Continuous Integration (CI) in Track Project: An Analysis

This document provides a comprehensive analysis of the Continuous Integration (CI) implementation across the Backend (Go) and ETL (Python) components of the Track project. The CI pipeline, orchestrated via GitHub Actions, is designed to ensure code quality, automate testing, and streamline the deployment process, significantly benefiting the development lifecycle.

The CI strategy employed in the Track project demonstrates several key strengths that contribute to a robust and efficient development workflow:

* **Comprehensive Code Quality Assurance:** Integrates static code analysis tools (GolangCI-Lint, Flake8) and SonarCloud/SonarQube to ensure high code quality, reduce technical debt, and promote maintainable codebases.
* **Robust Automated Testing:** Emphasizes extensive unit tests with coverage, and includes integration tests for the Backend, building high confidence in code changes and minimizing regressions.
* **Streamlined and Automated Deployment:** Features an automated deploy job for `main` and `sprint-*` branches, accelerating delivery, reducing manual errors, and improving release predictability.
* **Optimized Performance with Dependency Caching:** Utilizes caching for Go modules and Python pip dependencies, significantly reducing CI run times and providing faster feedback.
* **Clear and Understandable Workflow Structure:** `main.yml` files are logically organized with clear documentation, making the CI process transparent and easy to understand for developers.
* **Enforced Version Control Best Practices:** Implements `pre-commit` hooks to standardize commit messages, ensuring a clean, traceable, and easily understandable commit history.

<br>

## Contributions to Developers Summary

The CI pipeline significantly benefits developers by:

* **Accelerated Feedback Loop:** Provides immediate feedback on code changes, enabling early issue detection and faster fixes.
* **Guaranteed Code Quality & Consistency:** Enforces coding standards and performs continuous static analysis, leading to a high-quality, uniform codebase and reduced technical debt.
* **Increased Development Confidence:** Comprehensive automated testing builds confidence in changes, encouraging refactoring and faster feature delivery without regressions.
* **Streamlined Release Process:** Automates build, test, and deployment, freeing developers to focus on innovation instead of manual release tasks.
* **Clear Onboarding & Guidelines:** Detailed documentation and commit standardization simplify onboarding and ensure consistent development practices.
* **Enhanced Team Collaboration:** A shared CI process fosters quality, minimizes integration conflicts, and promotes smoother teamwork.
* **Proactive Risk Mitigation:** Integration with SonarCloud and SonarQube helps identify security vulnerabilities and design flaws early, preventing critical production issues.

<br>

<a href="#-summary">Go top</a>