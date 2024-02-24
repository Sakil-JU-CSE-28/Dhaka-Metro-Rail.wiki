_We decided to use github action_

# What is CI
Continuous Integration (CI) tools are software tools and platforms that facilitate and automate the continuous integration process in software development. These tools help development teams implement CI practices by automating code integration, building, testing, and deployment tasks.

They are essential to modern software development workflows and enable CI/CD  practices.

# 1. Github Actions

## Features
* Directly integrated into GitHub, making setting up and managing CI/CD workflows within the repository effortless.
* Uses YAML-based configuration files, providing a straightforward, version-controlled way to define CI/CD pipelines.
* Offers a marketplace with a wide range of pre-built actions created by GitHub and the community, enabling easy integration with various tools and services.
* Can be triggered based on various events, such as push, pull requests, or issue creation, allowing developers to set up workflows that respond to specific actions in the repository.
* Supports matrix builds, allowing developers to run the same job with multiple configurations. Additionally, parallel jobs enable faster execution of workflows by running tasks concurrently.
## Pros
* Seamlessly integrates with GitHub repositories, reducing the need for additional configuration or external services.
* The vast marketplace offers a wealth of pre-built actions, making it convenient for users to find and use actions for specific tasks, reducing the need to write custom scripts.
* Actions can be triggered automatically based on repository events, streamlining the development workflow and reducing manual intervention.
## Cons
* While free for public repositories, GitHub Actions has limitations for private repositories, including the number of free minutes and concurrent jobs, which might impact resource-intensive projects.
* Larger teams or private repositories may require additional paid minutes and resources, increasing costs.
* While the marketplace offers many actions, writing and maintaining custom actions might require more expertise and effort.

# 2. AWS CodePipeline
CodePipeline supports flexible pipeline stages and actions, enabling developers to customize their CI/CD workflows. As a managed service, CodePipeline handles the underlying infrastructure, scaling, and monitoring, reducing operational overhead. Real-time monitoring and notifications inform developers about pipeline events, ensuring efficient and reliable software delivery on AWS.
## Features:
* Natively integrates with various AWS services, simplifying the deployment of applications to AWS environments.
* Allows developers to define custom pipeline stages and actions. This flexibility enables the creation of sophisticated CI/CD workflows tailored to specific project requirements.
* As a fully managed service, AWS CodePipeline manages the underlying infrastructure, scaling, and maintenance, freeing developers from operational concerns.
* Can be set up and managed easily using the AWS Management Console or AWS CLI. 
* Provides real-time monitoring and notifications for pipeline executions, making it easy to track the progress of CI/CD workflows and respond to any issues promptly.
## Pros
* Being a managed service, AWS CodePipeline reduces the operational burden and ensures scalability and reliability.
* Easy setup and integration with other AWS services using familiar AWS tools simplify the CI/CD configuration process.
## Cons
* Advanced configurations and complex setups might require a deeper understanding of AWS services and architecture.
* Cost may vary depending on the number of pipeline executions and the services used in the CI/CD process.