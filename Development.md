## The structure

The project is structured using Gradle, the source is partially hand-written and partially generated out of Swagger definitions, the folders structure is as follows:
- `src/main/java` contains Java code framework the rest interface
- `src/main/generated` are generated classes - they should not be hand-edited
- `src/test/java` unit tests for the project
- `codegen` is a Gradle sub-project that generates code in `src/main/generated`
- `examples` has a some examples, please refer to [Examples](https://github.com/ari4java/ari4java/wiki/Examples) form more details

The easiest way to build is simply using the Gradle Wrapper script is bundled in the project to make it easier to get started, details to follow in the build section below.

## Build & Release Process

The order of operations:
1. Get latest Asterisk source & extract swagger docs
2. Build the project with generating the interface and implementation classes

### 1. Get latest Asterisk source
Step 1 has a helper script that'll clone the Asterisk source generating the data required for the APIs into the `codegen/src/main/resources/codegen-data` folder, these artefacts should be committed to the source repository.
In a command terminal change directory to the `codegen` folder and execute the `getApis.sh` script. The script downloads the Asterisk code into `codegen/tmp` keep this folder around to make the process quicker by performing a pull rather than a clone

### 2. Build

```
./gradlew clean :codegen:runCodegen build
```
You'll find the resulting jar file under the build/libs folder.

## Examples build
For local development of the examples add a `.build-examples` file (`touch .build-examples`) this will then include the examples folder and use gradles dependency substitution feature, otherwise change directory to the examples folder and use gradle from there.

## GitHub Action automation
The project has some actions to automate ARI version downloads & the release.
