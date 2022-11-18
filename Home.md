Welcome to the AlbertaSoftProductionDesignArchitecture wiki!
Software Processes and Agile Practices | 5
Module 1: Introduction to Processes
Processes and Practices
The Importance of a Process

Life Cycles and Sub-Processes

A software life cycle process refers to a process that covers the entire spectrum of software
development, from the product’s initial conception to its eventual retirement. A life cycle process is an
all-encompassing approach to software development, which may include sub-processes for major
releases and product evolution. Of particular interest for this course is building a new product, which
requires a process that organizes how to get the product from an idea in the client’s mind to working
Upon completion of this module, you will be able to:
 Summarize the concept of a process.
 Define the process terms: life cycle, phase, activity, task, work product, resource, and role.
 Understand the hierarchical relationships of: processes, phases, activities, and tasks.
 Differentiate between how tasks consume, use, and produce resources and work products.
 Determine how practices align with a process.
 Define and identify a practice and a methodology.
 Summarize key software engineering activities.
 Recognize the inputs and outputs of each activity.
 Summarize the phases of an example software engineering process.
 Identify the software engineering activities in each phase.
 Define project management tasks and activities that are ongoing throughout all phases: risk
management, performing estimation, and allocating resources.
 Understand the differences between expressing, gathering, and eliciting requirements.
Software Processes and Agile Practices | 6
software that an end-user experiences. The software life cycle processes presented in this course will
focus on this software development problem.
Processes and Phases
As noted before, a process is divided into multiple phases. For example, the phases of a process to
create a software product may be:
 Specification
 Design and Implementation
 Verification and Validation
Phases—or milestones—within a process need only be identified in a logical manner and organized so
that the phases contribute to the completion of the process.
Phases, Activities, and Tasks
For example, consider the Verification and Validation phase identified previously; one of the activities
within might be Executing Tests. Tasks related to the activity of executing tests could include:
 Writing test framework code
 Designing tests
 Writing tests
 Running tests
Tasks are where the real work gets done, no matter what process is used. Tasks are the small,
manageable units of work for the project. They are the building blocks for completing an activity,
finishing a phase, and ultimately completing a process.
Last Word on Phases
Adopting and adapting a suitable process will be key in structuring the work for a successful project.
Designing a process can start from scratch or may be based on one of the many process models that
have already been used successfully. A variety of process models will be presented during this course.
Every process model will have phases; however, there are major differences between models in terms
of what activities constitute their phases and the sequencing of the phases. Three types of process
models are:
 Linear process models – phases that happen sequentially, one after another
 Iterative process models – phases that are repeated in cycles
 Parallel process models – activities that occur concurrently
Software Processes and Agile Practices | 7
Tasks and Task Dependencies
As introduced above, tasks are the most basic unit of work that will be managed. Tasks in software
development include small pieces of work, such as:
 Write source code for a feature
 Design a feature
 Write documentation
 Install a library
 Test a feature
Tasks often have dependencies—for example, a task that must wait for another task to complete is said
to be dependent on that other task. Dependencies will impose a specific order for tasks to be
completed. It is important to understand and sequence dependent tasks appropriately.
For example, imagine a process that has been divided into three phases:
1. Specification
2. Design and Implementation
3. Verification and Validation
An activity within the second phase might be “designing user interfaces.” Tasks within this activity would
be ordered to reflect any identified dependencies. One task is to design the user interface look. Another
task is to design the user interface behaviour, which depends on having the look established.
Although this is a small example, it does illustrate the need to identify all task dependencies, to avoid
doing tasks out of order and wasting resources.
Tasks and Roles
Ultimately, it is specific people who perform the tasks. However when assigning tasks, it is good practice
to assign them to roles rather than a specific person (e.g., Sam) or even a specific position (e.g.,
Software Engineer). There are very good reasons to approach assignment of tasks in this manner. First,
even over a specific phase, people can change in an organization, so assigning tasks to roles is more
constant over the life of the project. Second, setting tasks to roles will help avoid any perceived personal
choices that can occur when assigning tasks to specific people instead of a given role.
A role is job-related activity assigned to a person. As mentioned above, a team member named Sam
may have a job title “Software Engineer”; however, one of his roles is to program. Any given
development team will have multiple members who can perform many roles, such as:
 Graphic designer
 Programmer
 Tester
 Project manager
 Product owner
Software Processes and Agile Practices | 8
Each role on a team describes specific skills that are needed to accomplish any given responsibility or
task. For example, a programmer may write code for a certain feature and this might then be assigned
to our example team member Sam, who is a Software Engineer. A tester will be assigned to test that
feature, and this role may be filled by a Junior Developer named Theresa.
A role performs a task.
Tasks and Work Products
A work product is an output produced by completing a specific task. Work products, of course, do
include the final product, but they also include other intermediate outputs such as design
documentation, requirements documents, source code, test cases, and project management artifacts
such as status reports and sign-off forms.
Since work products are outputs of tasks, we can say that a task produces a work product.
Work Products as Outputs and Inputs
As mentioned, some tasks depend on other tasks. So, the work product output of an earlier task will also
be the input for a subsequent task. For example, the output of a task to design a feature becomes the
input for a task to write the source code for that feature.
Not only does a task produce work products as output, it also uses work products from another task as
input.
Tasks and Resources
Completing any given task requires resources to advance or fund it, such as time, people, technology,
knowledge, and money.
A task consumes resources.
Practices
Practices 