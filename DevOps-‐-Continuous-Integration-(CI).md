<span id="objective">

## 🎯 Objective

This documentation describes the structure of the Continuous Integration (CI) process in the Frontend and Backend of the Track project. The configured pipeline uses GitHub Actions and aims to ensure the quality of the code of each base, run automated tests, build the application and send it for analysis in SonarCloud.

<br>

## 🧩 Summary
- 🎯 <a href="#objective">Objective</a>
- 🖥️ <a href="#frontend">FRONTEND</a> 
  - ⚙️ <a href="#ci-structure-frontend">CI Structure - Frontend</a> 
  - 🔍 <a href="#workflows-frontend">Workflows - Frontend</a> 
    - 🟢 <a href="#main-yml-front">main.yml</a> 
    - 🧹 <a href="#vueci-yml-front">vueci.yml</a>
	- 🟢 <a href="#merge-yml-front">merge.yml</a> 
    - 📋 <a href="#workflow-summary-frontend">Workflow Summary - Frontend</a> 
  - ✅ <a href="#considerations-frontend">Considerations - Frontend</a>
- 🧰 <a href="#backend">BACKEND</a> 
  - ⚙️ <a href="#ci-structure-backend">CI Structure - Backend</a> 
  - 🔍 <a href="#workflows-backend">Workflows - Backend</a>
    - 🟢 <a href="#main-yml-back">main.yml</a>
    - 🧹 <a href="#goci-yml-back">goci.yml</a>
	- 🟢 <a href="#merge-yml-back">merge.yml</a>
    - 📋 <a href="#workflow-summary-backend">Workflows Summary - Backend</a>
  - ✅ <a href="#considerations-backend">Considerations - Backend</a>
- 📊 <a href="#">ETL</a>
  - ⚙️ <a href="#">CI Structure - ETL</a> 
  - 🔍 <a href="#">Workflows - ETL</a> 
    - 🟢 <a href="#">*.yml</a> 
    - 🧹 <a href="#">*.yml</a> 
    - 📋 <a href="#">Workflow Summary - ETL</a> 
  - ✅ <a href="#">Considerations - ETL</a>


<br>

<span id="frontend">

---
# <div align="center">FRONTEND</div>
---

<br>

<span id="ci-structure-frontend">

## ⚙️ CI Structure - Frontend

The CI framework on the frontend is divided into 3 actions, but each one corresponds to a function.

- `main.yml` — Executed on pull requests to the main branches (`main`, `sprint-*`).
- `vueci.yml` — Executed on every push to the development branches (`**`).
- `merge.yml` — Executed when there is a merge between the development branch and the main branch.

Both workflows use:

- **Node.js 18.x**
- **NPM for dependencies**
- **Automated tests**
- **ESLint + prettier**
- **SonarCloud (for `main` and `merge`)**
- **SonarQube Community (for `vueci`)**


<br>

<span id="workflows-frontend">

## 🔍 Workflows - Frontend

Below are the two Continuous Integration (CI) workflows used in the frontend, explaining how they work and with a summary of the main differences between them:

<span id="main-yml-front">

### 🟢 `main.yml` — Build, Test and Sonar Analysis

```yml
name: Build, Test and Sonar Analysis

on:
  pull_request:
    branches:
      - 'main'
      - 'sprint-1'
      - 'sprint-2'
      - 'sprint-3'

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # important for SonarQube PR analysis

      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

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

      - name: Build application
        run: npm run build

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/lcov.info

  sonarqube-cloud:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: build-and-test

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
    needs: build-and-test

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
```

Runs on **pull requests** for main branches. Steps:

1. **Checkout the repository** with full history (`fetch-depth: 0`)
2. **Setup Node.js** with version `18.x`
3. **Install dependencies** (`npm install --no-package-lock`)
4. **Run tests with coverage** (`npm run test:coverage`)
5. **Build the application** (`npm run build`)
6. **Sends code coverage to remote SonarCloud and SonarQube Community**

> 📌 **Trigger:** `pull_request` on the branches `main`, `sprint-1`, `sprint-2`, `sprint-3`.

<br>

<span id="vueci-yml-front">

### 🧹 `vueci.yml` — Lint+Prettier+Test+SonarQube

```yml
name: Lint+Prettier+Test+SonarQube

on:
  push:
    branches:
      - '**'

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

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

      - name: Run tests with coverage
        run: npm run test:coverage

      - name: Build application
        run: npm run build

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/lcov.info

  sonarqube-selfhosted:
    name: SonarQube Self-hosted Analysis
    runs-on: ubuntu-latest
    needs: lint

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

      - name: Run SonarQube Scanner
        uses: sonarsource/sonarqube-scan-action@v2
        with:
          args: >
            -Dsonar.projectKey=Track-5Sem2025Front
            -Dsonar.sources=.
            -Dsonar.host.url=http://144.22.212.19:9001
            -Dsonar.login=${{ secrets.SONAR2_TOKEN }}
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
```

Runs every **push** on development branches. Steps:

1. **Repository checkout**
2. **Node.js setup** with version `18.x`
3. **Installation of dependencies** (`npm ci`)
4. **Execution of ESLint with auto-fixation** (`npm run lint:fix`)
5. **Build of the application** (`npm run build`)
6. **Execution of tests and generation of coverage** (`npm run test:coverage`)
7. **Sends code coverage to the remote SonarQube Community**

> 📌 **Trigger:** `push` on branches `**`.

<br>

<span id="merge-yml-front">

### 🟢 `merge.yml` — Build, Test and SonarCloud on Merge to Main

```yml
name: Build, Test and SonarCloud on Merge to Main

on:
  push:
    branches:
      - main

jobs:
  build-and-analyze:
    if: |
      startsWith(github.event.head_commit.message, 'Merge pull request') &&
      (contains(github.event.head_commit.message, 'sprint-1') ||
       contains(github.event.head_commit.message, 'sprint-2') ||
       contains(github.event.head_commit.message, 'sprint-3'))
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # importante para análise Sonar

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

      - name: Build application
        run: npm run build

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/lcov.info

  sonarqube-cloud:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: build-and-analyze

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage
          path: coverage

      - name: SonarCloud Scan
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
            -Dsonar.branch.name=main
            -Dsonar.verbose=true
```

Runs each **merge acceptance** of an open PR from the `sprint-*` development branch to `main`. Steps:

1. **Checkout the repository**
2. **Setup Node.js** with version `18.x`
3. **Install dependencies** (`npm ci`)
4. **Run tests and generate coverage** (`npm run test:coverage`)
5. **Build the application** (`npm run build`)
6. **Send code coverage to the SonarCloud remote, for main**

> 📌 **Trigger:** `merge` accepted from `sprint-*` branches to `main`.

<br>

<span id="workflow-summary-frontend">

### 📋 **Workflow Summary - Frontend**

| Archive | Event (`on`) | Monitored Branches | Executed Steps |
|---------|--------------|--------------------|----------------|
| `main.yml` | `pull_request` | `main`, `sprint-1`, `sprint-2`, `sprint-3` | Checkout, Setup Node, Install, Tests with coverage, Build, SonarCloud and SonarQube |
| `vueci.yml` | `push` | `feature/**`, `fix/**`, `hotfix/**`, `release/**` | Checkout, Setup Node, Install, ESLint, Build, Tests, Coverage, SonarQube |
| `merge.yml` | `merge accepted` | `main` | Checkout, Setup Node, Install, Test, Coverage and SonarCloud |

<br>

<span id="considerations-frontend">

## ✅ Considerations - Frontend
- The three workflows complement each other:
- `main.yml` ensures quality before merges.
- `vueci.yml` allows for quick local validations on development branches.
- `merge.yml` sends data to the main branch in sonarcloud, incrementing the verified code.

<br>

<span id="backend">

---
# <div align="center">BACKEND</div>
---

<br>

<span id="ci-structure-backend">

## ⚙️ CI Structure - Backend

The CI structure in the backend is also divided into three main files:

- `main.yml` — Executed on pull requests to the main branches (`main`, `sprint-*`).
- `goci.yml` — Executed on each push to the development branches (`**`).
- `merge.yml` — Executed on Merge Accepted from `sprint-*`to `main`.

Both workflows use:
- **Go 1.22.1**
- **Tests with coverage**
- **GolangCI-Lint**
- **Build the application**
- **SonarCloud or SonarQube**

<br>

<span id="workflows-backend">

## 🔍 Workflows - Backend

Below are the three Continuous Integration (CI) workflows used in the backend, explaining how they work and with a summary of the main differences between them:

<span id="main-yml-back">

### 🟢 `main.yml` — Build, Test and SonarCloud Analysis

```yml
name: Build, Test and SonarCloud Analysis

on:
  pull_request:
    branches:
      - main
      - sprint-1
      - sprint-2
      - sprint-3

jobs:
  build-and-test:
    name: Build and Test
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

      - name: Cache Go modules
        uses: actions/cache@v4
        with:
          path: |
            ~/go/pkg/mod
            ~/.cache/go-build
          key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}
          restore-keys: |
            ${{ runner.os }}-go-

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
            -tags=integration \
            -vet=off

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: src/coverage.out

      - name: Build application
        working-directory: src
        run: go build -v ./...

  sonarcloud-analysis:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: build-and-test

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22.1'

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: src

      - name: SonarQube Scan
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
            -Dsonar.host.url=https://sonarcloud.io
            -Dsonar.pullrequest.key=${{ github.event.pull_request.number }}
            -Dsonar.pullrequest.branch=${{ github.head_ref }}
            -Dsonar.pullrequest.base=${{ github.base_ref }}
            -Dsonar.verbose=true

  sonarqube-selfhosted:
    name: SonarQube Self-hosted Analysis
    runs-on: ubuntu-latest
    needs: build-and-test
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: src

      - name: Set up Java 17 for SonarScanner
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: 17

      - name: Install dependencies (scanner needs)
        run: npm install

      - name: Run SonarQube Scanner (CLI)
        env:
          SONAR_TOKEN: ${{ secrets.SONAR2_TOKEN }}
        run: |
          wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
          unzip sonar-scanner-cli-5.0.1.3006-linux.zip
          ./sonar-scanner-5.0.1.3006-linux/bin/sonar-scanner \
            -Dsonar.projectKey=Track-5Sem2025Server \
            -Dsonar.projectName=Track-5Sem2025Server \
            -Dsonar.projectVersion=1.0 \
            -Dsonar.sources=src \
            -Dsonar.language=go \
            -Dsonar.sourceEncoding=UTF-8 \
            -Dsonar.go.coverage.reportPaths=src/coverage.out \
            -Dsonar.exclusions=**/*_test.go,**/models/**,**/dto/**,**/docs/** \
            -Dsonar.coverage.exclusions=**/*_test.go,**/models/**,**/dto/**,**/docs/** \
            -Dsonar.host.url=http://144.22.212.19:9001 \
            -Dsonar.login=$SONAR_TOKEN \
            -Dsonar.verbose=true
```

Executed on **pull requests** from the task branches to the main `sprint-*` and `main` branches. Steps:

1. **Checkout of the repository**
2. **Setup of Go** with version `1.22.1`
3. **Cache and download of dependencies**
4. **Installation of dependencies** (`go mod tidy` and `go mod download`)
5. **Creation of `.env` files with secrets**
6. **Execution of tests with coverage and generation of `coverage.out`**
7. **Upload of the coverage report**
8. **Build of the application** (`go build -v ./...`)
9. **Sending code coverage to SonarCloud and SonarQube**

> 📌 **Trigger:** `pull_request` on the branches `main`, `sprint-1`, `sprint-2`, `sprint-3`

<br>

<span id="goci-yml-back">

### 🧹 `goci.yml` — GolangCI-Lint and Quick Tests

```yml
name: GolangCI-Lint and Quick Tests

on:
  push:
    branches:
      - '**'  # roda em todos os pushs para qualquer branch.
                
jobs:
  lint:
    name: Run GolangCI-Lint
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.22.1'
          cache: false

      - name: Cache Go Modules
        uses: actions/cache@v4
        with:
          path: |
            ~/go/pkg/mod
            ~/.cache/go-build
          key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}
          restore-keys: |
            ${{ runner.os }}-go-

      - name: Install GolangCI-Lint
        run: |
          curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh -s -- -b $(go env GOPATH)/bin v1.64.8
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

  quick-test:
    name: Build, Test and SonarQube Analysis
    runs-on: ubuntu-latest
    needs: lint

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.22.1'

      - name: Cache Go modules
        uses: actions/cache@v4
        with:
          path: |
            ~/go/pkg/mod
            ~/.cache/go-build
          key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}
          restore-keys: |
            ${{ runner.os }}-go-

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

      - name: Build application
        working-directory: src
        run: go build -v ./...

      - name: Run tests and generate coverage report
        working-directory: src
        run: |
          go test ./... -coverprofile=coverage.out -covermode=atomic

      - name: SonarQube Scan (Docker Remote)
        uses: SonarSource/sonarqube-scan-action@v5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR2_TOKEN }}
        with:
          args: >
            -Dsonar.projectKey=Track-5Sem2025Server
            -Dsonar.sources=src
            -Dsonar.host.url=http://144.22.212.19:9001
            -Dsonar.login=${{ secrets.SONAR2_TOKEN }}
            -Dsonar.go.coverage.reportPaths=src/coverage.out
            -Dsonar.verbose=true
```

Executed every **push** on development branches. Steps:

1. **Repository checkout** with full history (`fetch-depth: 0`)
2. **Go setup** with version `1.22.1` (no setup-go internal cache)
3. **Go module cache**
4. **GolangCI-Lint installation** with version `1.64.8`
5. **Code formatting** with `go fmt ./...`
6. **Execution of `golangci-lint run`**
7. **Running gotest for code coverage `go test ./...`**
8. **Sending data to SonarQube Community**

> 📌 **Trigger:** `push` on branches `**`.

<br>

<span id="merge-yml-back">

### 🟢 `merge.yml` — Build, Test and SonarCloud on Merge to Main (Go)

```yml
name: Build, Test and SonarCloud on Merge to Main (Go)

on:
  pull_request:
    types: [closed]
    branches:
      - main

jobs:
  build-and-analyze:
    if: github.event.pull_request.merged == true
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

      - name: Cache Go modules
        uses: actions/cache@v4
        with:
          path: |
            ~/.cache/go-build
            ~/go/pkg/mod
          key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}
          restore-keys: |
            ${{ runner.os }}-go-

      - name: Download Go dependencies
        working-directory: src
        run: |
          if [ ! -f go.sum ]; then
            go mod tidy
          fi
          go mod download

      - name: Run tests with coverage and generate reports
        working-directory: src
        run: |
          EXCLUDE_DIRS="dto models docs"
          PACKAGES=$(go list ./... | grep -Ev "$(echo $EXCLUDE_DIRS | sed 's/ /|/g')")
          go test $PACKAGES \
            -coverprofile=coverage.out \
            -covermode=atomic \
            -coverpkg=./... \
            -tags=integration \
            -vet=off

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: src/coverage.out

  sonarcloud-analysis:
    name: SonarCloud Analysis
    runs-on: ubuntu-latest
    needs: build-and-analyze

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22.1'

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: src

      - name: SonarCloud Scan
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
            -Dsonar.host.url=https://sonarcloud.io
            -Dsonar.branch.name=main
            -Dsonar.verbose=true

  sonarqube-selfhosted:
    name: SonarQube Self-hosted Analysis
    runs-on: ubuntu-latest
    needs: build-and-analyze
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Download coverage report
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: src

      - name: Set up Java 17 for SonarScanner
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: 17

      - name: Cache SonarScanner CLI
        id: cache-scanner
        uses: actions/cache@v4
        with:
          path: sonar-scanner
          key: sonar-scanner-5.0.1

      - name: Download SonarScanner CLI (if cache miss)
        if: steps.cache-scanner.outputs.cache-hit != 'true'
        run: |
          wget -q https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
          unzip -q sonar-scanner-cli-5.0.1.3006-linux.zip
          mv sonar-scanner-5.0.1.3006-linux sonar-scanner

      - name: Run SonarQube Scanner (CLI)
        env:
          SONAR_TOKEN: ${{ secrets.SONAR2_TOKEN }}
        run: |
          ./sonar-scanner/bin/sonar-scanner \
            -Dsonar.projectKey=Track-5Sem2025Server \
            -Dsonar.projectName=Track-5Sem2025Server \
            -Dsonar.projectVersion=1.0 \
            -Dsonar.projectBaseDir=. \
            -Dsonar.sources=src \
            -Dsonar.sourceEncoding=UTF-8 \
            -Dsonar.go.coverage.reportPaths=src/coverage.out \
            -Dsonar.exclusions=**/*_test.go,**/models/**,**/dto/**,**/docs/** \
            -Dsonar.coverage.exclusions=**/*_test.go,**/models/**,**/dto/**,**/docs/** \
            -Dsonar.host.url=http://144.22.212.19:9001 \
            -Dsonar.login=$SONAR_TOKEN \
            -Dsonar.verbose=true
```

Executed when Merge is finished, to send data from the `sprint-*` branch to `main`.

1. **Checkout of the repository**
2. **Setup of Go** with version `1.22.1`
3. **Cache and download of dependencies**
4. **Installation of dependencies** (`go mod tidy` and `go mod download`)
5. **Creation of `.env` files with secrets**
6. **Execution of tests with coverage and generation of `coverage.out`**
7. **Upload of the coverage report**
8. **Build of the application** (`go build -v ./...`)
9. **Sending code coverage to SonarCloud and SonarQube**

> 📌 **Trigger:** Merge completed and code pushed to `main`

<br>

<span id="workflow-summary-backend">

### 📋 **Workflow Summary - Backend**

| File | Event (`on`) | Monitored Branches | Executed Steps |
|------|--------------|--------------------|----------------|
| `main.yml` | `pull_request` | `main`, `sprint-1`, `sprint-2`, `sprint-3` | Checkout, Setup Go, Cache, .env, Tests with coverage, Build |
| `goci.yml` | `push` | `**` | Checkout, Setup Go, Cache, golangci-lint, gofmt |
| `merge.yml`| `merge closed` | `sprint-*` | Checkout, Setup Go, Cache, .env, Tests with coverage, Build |

<br>

<span id="considerations-backend">

## ✅ Considerations - Backend

- `main.yml` ensures tests with coverage and build for validation before merging.
- `vueci.yml` performs lint and automated code formatting in development branches.
- `merge.yml` only sending data to the main SonarQube branch, project closed in development branch.