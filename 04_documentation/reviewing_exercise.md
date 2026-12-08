# Generating and reviewing code

Let us get familiar with code review tools and practices.

Two deadlines, with two deliverables:

- Submit your code issue until Monday, **December 14, 2026, 16:00** (expected number of submissions: 19)
- Review your assigned Pull Request until Friday, **December 18, 2026, 16:00**

**Note:** In this exercise, we use GenAI tools, which evolve rapidly. Feedback and suggestions are very welcome - [open an issue](https://github.com/Simulation-Software-Engineering/Lecture-Material/issues).

## Prerequisites

Any of the following, in different [GenAI intensity levels](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software) (similar tools are fine):

- Chat: Login to the [Responsible AI](https://rai.uni-stuttgart.de) or to [Blablador](https://blablador.fz-juelich.de/) (use the Helholtz ID to login with your university credentials)
- Local agent: Set up [OpenCode](https://opencode.ai/) or the coding agent of your choice. You can get [API access to the Blablador models](https://sdlaml.pages.jsc.fz-juelich.de/ai/guides/blablador_api_access/), or use the provided free ones.
- Cloud agent: Get access to [GitHub Education](https://github.com/education/students). After verification, according to GitHub, it might take up to 72h for the features to be available. Alternatively, connect another agent to that repository.

Similar tools are fine. You will use these to assist with generating and reviewing code.

## Overview

In this exercise, you will work responsibly with AI tools to develop code, review it, and use more AI tools for an additional review.
More specifically, you will:

1. Develop some code:
   1. Create a repository on GitHub
   2. Use a GenAI tool to develop some code and the corresponding Dockerfile
   3. Publish the first implementation as a pull request to your main branch
   4. Review the generated code with another tool and apply or comment on the suggestions in one or more commits
   5. Open an issue in the [exercise repository](https://github.com/Simulation-Software-Engineering/reviewing-exercise) titled `[username] Reviewing exercise submission`
2. Review someone else's code:
   1. Find good review examples from your Challenge project
   2. Review the code of the N+1 submission as a human (where N the number of your issue)

## Generate code

Generating code can be very useful to kick-start a project, which will need iterations.

**Important note:** Always check for mistakes and check everything you do not understand with the respective documentation.
You are entering dangerous territory: AI tools have particular strengths, but also weaknesses, and they will very often confidently give wrong answers (and code with bugs), which might not be immediately visibly wrong.
You remain in control and responsible for your projects.

Now that we have set some guidelines, let's see the strengths in action. In your tool of choice (see "prerequisites"):

Choose to implement one of the following (in Python or C++), which will need to run in a Docker container, read some input file(s), and generate some output file(s):

- Option A: An application to solve the 2D heat equation.
- Option B: An application to simulate the motion of a mass-spring-damper system.
- Option C: An application to simulate a simple electrical circuit.
- Option D: An application to visualize the temperature evolution of the sea surface from [given data sets](https://psl.noaa.gov/data/gridded/data.cobe2.html).
- You can work on your own small simulation software idea as well, but ask for approval first.

You are free to use any AI intensity level you prefer (from a chat assisting you with suggestions, to an agent fully implementing the code), but you have to describe what tools and prompts you used, in detail.

See some [recommendations for working with agents](https://everse.software/RSQKit/constrained_local_tool_using_agents) (and related pages for other intensity levels).

Commit in a `feature` branch of a new repository and open a merge request from the branch `feature` to the `main` branch. Make sure to give a good PR title and description, as if you were really contributing this code. **Write the description as a human, because another human will read it!** Remember to describe what tools and prompts you used, in detail.

## Get an automated review

Use another tool (or the same tool in another session) to review the code you produced.
Apply the suggestions as separate commits, or comment on the ones you do not agree with.

GitHub Copilot can automatically review a pull request. Add it as a reviewer and wait for it to submit a review.
Optional: Give [custom instructions to Copilot](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions) (such as [code reviewer](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions/code-reviewer)). You could directly ask Copilot (agent) to apply specific suggestions in the same branch or in separate PRs.

At the end of this step, the PR should be ready for a human to review it.

## Find examples from your Challenge project

In the issue you just opened, edit the description and:

- Add 1-3 examples of pull/merge requests with extensive review.
- Comment: What do reviewers seem to typically focus on? How does that differ from the automatic review you got?

## Review someone else's code

Shortly after you opened your issue to submit your code, another student opened the next one. Review that code. The last one (after the submission deadline) reviews the first one.
You do not need to wait for the first deadline, if your assigned PR is already ready to review.

Assume that this code was written by another human being, but keep in mind that an assistant is involved. Be kind and thorough, and leave some comments in the pull request. Make sure to:

- Describe what you understand this PR does.
- Does the code run? Does it do the right thing?
- Mention what you like about it
- Add [inline comments and at least one inline code suggestion](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/commenting-on-a-pull-request)
- Question parts that do not make sense to you - ask for clarifications. Are the "why" and "how" clear?
- Could parts of the code be made simpler?
- Comment on individual aspects such as documentation, testing, design, corner cases, and potential bugs. See the [Google Reviewer Guidelines](https://google.github.io/eng-practices/review/reviewer/) for some ideas.

Your goal with any code review is to help the author improve the contribution to a state that can be accepted into the project.

If you have any suggestions on better use of the described tools, add them to your review.

