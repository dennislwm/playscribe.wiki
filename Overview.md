# Workflow

This project uses several methods and products to optimize your workflow.

* Uses a version control system (**GitHub**) to track your changes and collaborate with others.
* Uses a diagram as code tool (**Mermaid**) to draw any system design or diagram.
* Uses a Python LLM-enabled CLI (**[fabric](https://github.com/danielmiessler/fabric)**) to automate summarization of a transcript.
* Uses a cloud LLM (**ChatGPT**) to provide an LLM API function.
* Uses a build tool (**Makefile**) to automate your build tasks.
* Uses a containerization platform (**Docker**) to run your application in any environment.
* Uses a continuous delivery pipeline (**GitHub Actions**) to download and summarize a YouTube transcript.
* Uses a continuous integration pipeline (**GitHub Actions**) to automate your Docker image build and deployment.
* Uses an artifactory (**Docker Hub**) to store and pull your image.
* Uses a cloud workflow automation and integration tool (**Pipedream**) to integrate the different services.
* Uses a cloud message application (**Telegram**) as a chat messaging service.
* Uses a cloud messaging bot (**Telegram Bot**) for a summarization as a service.

# Security

* A manual approval is required by at least one specified GitHub user in the CD pipeline to deploy a Docker image to Docker Hub.
* A verification step that checks the `username` with a list of allowed Telegram users in the Pipedream workflow.

# High Level Overview of System

This is a high level overview of the system design and resources:

1. The User sends a command with YouTube URL, i.e. `/<command> <URL>`, to a Telegram Bot that will trigger an automation workflow.

2. The workflow updates the file content of this GitHub project, which will trigger a CI pipeline.

3. The CI pipeline runs the application and saves the summary in a file `examples/result.txt`.

4. After a delayed step, the workflow automatically reads, and truncates the file content of the summary.

5. The workflow then replies the User with a message containing the truncated summary and a link.

```mermaid
%%{ init: { 'theme': 'dark' } }%%
flowchart TD
  user01["Sends a command with YouTube URL"]
  user02["Receives a message with truncated summary and link"]
  subgraph User
    start("Start Telegram Bot")-->user01-->user02-->finish("End Telegram Bot")
  end

  flow_step01["Telegram Bot Command Received"]
  flow_step03["GitHub Update File Content"]
  flow_step05["GitHub Get File Content"]
  flow_step07["Telegram Bot Reply Message"]
  subgraph Pipedream Workflow
    user01-->flow_step01
    flow_step01-->step02["Verification"]-->flow_step03-->step04("Workflow Delay")-->flow_step05-->step06("Python Truncate Summary")-->flow_step07
    flow_step07-->user02
  end

  subgraph GitHub CI Actions
    flow_step03-->job01["Setup Python on Ubuntu"]-->job02["Install Python dependencies"]-->job03["Pull custom Docker image"]-->job04["Run application and save summary"]-->flow_step05
  end

  subgraph GitHub CD Actions
    cd01["Build Docker image"]-->cd02["Publish Docker image"]-->cd03["Manual Approval"]-->cd04["Validate Docker image"]
  end
```
