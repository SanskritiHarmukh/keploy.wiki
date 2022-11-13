# What is Keploy SDK 💼 ?

A Keploy SDK is a language-specific library that offers APIs to do the following:

1. Capture all the network calls like

   - API Request
   - Dependency calls
   - API Response

2. Replay the API request with captured dependency mocks to identify noisy fields. Read more about how [Keploy de-noising](https://docs.keploy.io/docs/concepts/general-glossary#3-noisy-field) works.
3. Replay all the test-cases captured and mock the dependencies for the application

Comparing the expected and actual responses for an API call happens at the [Keploy Server](https://github.com/SanskritiHarmukh/keploy/wiki/Keploy-Server-Installation).

A Keploy SDK enables you to not call the external dependencies while testing APIs, eliminating the need to setup test-environment.
This allows the application to use the full power of the programming language, and isolate itself from external dependencies.

# **Choose programming language to integrate Keploy SDK.**
## 1️⃣ Go
<h3>
<details>
<summary> Go-SDK </summary>

▶️ [How to use keploy Go SDK?](https://docs.keploy.io/docs/go/)

▶️ [Integration with gotest](https://docs.keploy.io/docs/go/integration-with-go-test)

▶️ [Go SDK package reference](https://pkg.go.dev/github.com/keploy/go-sdk)

▶️ [Go Supported frameworks](https://docs.keploy.io/docs/go/supported-frameworks)

▶️ [Sample applications for Keploy Go-SDK](https://github.com/keploy/samples-go)

</details>
</h3>

## 2️⃣ Java
<h3>
<details>
<summary> Java-SDK </summary>

▶️ [How to use keploy Java SDK?](https://docs.keploy.io/docs/java/installation)

▶️ [Integration with junit](https://docs.keploy.io/docs/java/integration-with-Junit)

▶️ [Java SDK package reference](https://search.maven.org/artifact/io.keploy/keploy-sdk)

▶️ [Sample applications for Keploy Go-SDK](https://github.com/keploy/samples-java)

</details>
</h3>

## 3️⃣ Typescript
<h3>
<details>
<summary> Typescript-SDK </summary>

▶️ [How to use keploy Typescript SDK?](https://docs.keploy.io/docs/typescript/installation)

▶️ [Configure keploy to generate e2e tests](https://docs.keploy.io/docs/typescript/generate-tests)

▶️ [Integration with Mocha](https://docs.keploy.io/docs/typescript/testing#integration-with-mocha-testing-framework)

▶️ [Unit test with Octokit](https://docs.keploy.io/docs/typescript/mock-library)

▶️ [Typescript Supported Frameworks](https://docs.keploy.io/docs/typescript/supported-frameworks)

</details>
</h3>

## 4️⃣ Python (WIP)
<h3>
<details>
<summary> Python-SDK </summary>

▶️ [Add Python SDK](https://github.com/keploy/keploy/issues/58)

</details>
</h3>

