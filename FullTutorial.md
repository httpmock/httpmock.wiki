# Tutorial: Mocking HTTP Servers in Rust

## Introduction

When developing applications that interact with external HTTP services, such as third-party APIs, authentication providers, or data sources, testing can become challenging. These services may not always be available during automated tests or when prototyping a new service. To ensure that our applications behave correctly and use these APIs as expected, we require tools that enable us to verify outgoing requests and simulate API responses tailored to our specific use cases and test scenarios. This is where mocking libraries can help.

HTTP mocking libraries provide the functionality to create an HTTP server and configure it to handle custom request/response scenarios. While most libraries offer the ability to mock HTTP servers in automated tests, some even allow running a configurable standalone server application capable of mimicking APIs for multiple applications simultaneously. In this article, we will explore how we can utilize these tools to mock HTTP services in Rust effectively.

## Building the App
Let's consider a scenario where we are developing a Rust application responsible for creating GitHub repositories on our behalf. To accomplish this, we will utilize the GitHub REST API. Our objective is to write automated tests that validate the application's behavior by simulating HTTP responses from GitHub.

Let's get started! Begin by creating a new cargo package for our application and naming it github_api_client:

```shell
cargo new github_api_client --bin
```

Next, we need to include the necessary libraries as dependencies in our `Cargo.toml` file:
```toml
[dependencies]
isahc = { version = "1.6", features = ["json"]}
serde_json = "1.0"
anyhow = "1.0"
```

Here, we specify the following libraries:

- `isahc` serves as our HTTP client library.
- `serde_json` simplifies JSON serialization and deserialization.
- `anyhow` enables the creation of custom error types.

By including these dependencies, we lay the foundation for developing our GitHub API client in Rust.

## Accessing the GitHub REST API with Our Client

Now, let's enhance the code to enable access to the GitHub REST API. We'll create a `GithubClient` structure that encapsulates all the necessary logic for interacting with the GitHub API.

`main.rs`:
```rust
use isahc::{ReadResponseExt, Request, RequestExt};
use serde_json::{json, Value};
use anyhow::{Result,ensure};

pub struct GithubClient {
    base_url: String,
    token: String,
}

impl GithubClient {
    pub fn new(token: &str, base_url: &str) -> GithubClient {
        GithubClient { base_url: base_url.into(), token: token.into() }
    }

    pub fn create_repo(&self, name: &str) -> Result<String> {
        let mut response = Request::post(format!("{}/user/repos", self.base_url))
            .header("Authorization", format!("token {}", self.token))
            .header("Content-Type", "application/json")
            .body(json!({ "name": name, "private": true }).to_string())?
            .send()?;

        let json_body: Value = response.json()?;

        ensure!(response.status().as_u16() == 201, "Unexpected status code");
        ensure!(json_body["html_url"].is_string(), "Missing html_url in response");

        return Ok(json_body["html_url"].as_str().unwrap().into());
    }
}

fn main() {
    let github = GithubClient::new("<github-token>", "https://api.github.com");
    let url = github.create_repo("myRepo").expect("Cannot create repo");
    println!("Repo URL: {}", url);
}
```

Our client library currently provides a single method called create_repo. This method takes the repository name as an argument and returns a Result object. The Result object contains the repository URL as a string value.

To keep things simple in this example, we use the anyhow crate for generic error handling purposes. This allows for easier and more consistent error handling throughout the library.

## The Problem
Now that our app is functional, it's important to write tests to ensure that it doesn't have any obvious problems.

One challenge we face is finding a suitable target for mocking, which allows us to test the behavior of our client in different scenarios. In our case, the Request::post function of the HTTP client seems like a good starting point. This function is the last one called by our GitHub client before it sends a request to the GitHub API servers.

However, mocking HTTP clients can be impractical, especially if there is no dedicated mocking library available for the specific HTTP client we are using. In a larger application, re-implementing a significant portion of the HTTP client's API would be necessary to adequately simulate request/response scenarios. So, what can we do in this situation?

## The Solution

To conveniently test our GitHub API client, we can utilize an HTTP mocking library. These libraries can assist us with two important testing objectives:

- Verifying the correctness of all HTTP requests sent by our client. This involves ensuring that all expected values are present in the requests.
- Simulating HTTP responses from the GitHub API to assess our client's ability to handle them correctly.

Currently, there are several Rust libraries available that can aid us in achieving these goals:

- `mockito`: A versatile HTTP mocking library that allows us to define custom request/response scenarios.
- `httpmock`: Another comprehensive HTTP mocking library offering a range of features for simulating various API responses.
- `wiremock-rs`: A library that supports creating mock servers and defining detailed expectations for API interactions.
- `httptest`: An HTTP testing library allowing us to easily mock HTTP requests and responses.

By leveraging these libraries, we can effectively test our GitHub API client's behavior under different scenarios.

The following comparison matrix shows how the libraries compare to each other:

| Library   | Execution | Custom Matchers | Mockable APIs | Sync API | Async API | Stand-alone Mode |
|-----------|-----------|-----------------|---------------|----------|-----------|------------------|
| mockito   | serial    | no              | 1             | yes      | no        | no               |
| httpmock  | parallel  | yes             | ∞             | yes      | yes       | yes              |
| httptest  | parallel  | yes             | ∞             | yes      | no        | no               |
| wiremock  | parallel  | yes             | ∞             | no       | yes       | no               |

Based on the comparison matrix, `httpmock` stands out as the most comprehensive package. It offers a wide range of features, making it the ideal choice in many cases. However, it's worth noting that many of the features discussed in this text can also be found in other libraries.
