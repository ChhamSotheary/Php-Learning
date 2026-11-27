# មេរៀនទី ១៣៦៖ CI/CD សម្រាប់ Docker image

## គោលដៅ

- យល់ពី build, verify និង publish image ដោយស្វ័យប្រវត្តិ។
- បង្កើត GitHub Actions workflow សម្រាប់ GHCR។
- កំណត់ permission តិចបំផុត និងរក្សា secret ឱ្យមានសុវត្ថិភាព។

## ១. CI/CD flow

Workflow ធម្មតាមានជំហាន checkout source, ដំណើរការ checks/tests ដែល project ត្រូវការ, setup Buildx, authenticate ទៅ registry និង build/push image ដោយ tag តាម commit។ ក្នុងមេរៀននេះបង្ហាញ publish ពេល push ទៅ branch <code>main</code>; បន្ថែម test/build validation ជំហានមុន publish សម្រាប់ repo ពិត។

## ២. GitHub Actions workflow

បង្កើត <code>.github/workflows/docker-image.yml</code>៖

~~~yaml
name: Build and publish Docker image

on:
  push:
    branches: ["main"]

permissions:
  contents: read
  packages: write

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ghcr.io/your-lowercase-owner/your-lowercase-repository

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v4

      - name: Set up Buildx
        uses: docker/setup-buildx-action@v4

      - name: Sign in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ env.IMAGE_NAME }}:${{ github.sha }}
~~~

ប្តូរ <code>IMAGE_NAME</code> ទៅ path lowercase របស់ package នៅ GHCR និងផ្ទៀងផ្ទាត់ action versions តាមឯកសារផ្លូវការនៅពេលដាក់ប្រើ។ <code>GITHUB_TOKEN</code> ផ្តល់ដោយ GitHub Actions; មិនចាំបាច់បង្កើត token ផ្ទាល់ខ្លួនសម្រាប់គំរូនេះទេ។

## ៣. សុវត្ថិភាព workflow

- កុំ publish image ពី pull request មិនទុកចិត្ត។
- ប្រើ <code>permissions</code> ត្រឹមតែ <code>contents: read</code> និង <code>packages: write</code> ដែលឧទាហរណ៍នេះត្រូវការ។
- កុំ echo token ឬបង្ហាញ environment ទាំងអស់ក្នុង log។
- ដាក់ test/scan មុន publish និងប្រើ protected branch/environment សម្រាប់ release សំខាន់។
- ប្រើ immutable tag ដូចជា commit SHA ហើយបង្កើត version tag តាម release policy។
- ពិនិត្យ action ដែលប្រើ និងដាក់កំណែជាក់លាក់ ឬ commit SHA តាម policy សន្តិសុខរបស់ក្រុម។

## ៤. ទាញយក image

បន្ទាប់ពី workflow ជោគជ័យ អ្នកដែលមាន permission អាច pull image តាម tag commit៖

~~~bash
docker pull ghcr.io/your-lowercase-owner/your-lowercase-repository:COMMIT_SHA
~~~

ក្នុង production កត់ត្រា digest ដែលបាន deploy ដើម្បីភ្ជាប់ release ទៅ artifact ដែលមិនផ្លាស់ប្តូរ។

## លំហាត់

កែ workflow ឱ្យ build បានតែពេលមាន Dockerfile, បន្ថែមជំហាន PHP checks ដែល project មាន និងបោះពុម្ព image តាម commit SHA។ ពិនិត្យថា pull request មិនមានសិទ្ធិ publish package។

## ឯកសារយោង

- [Docker Build with GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [GitHub Actions permissions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
