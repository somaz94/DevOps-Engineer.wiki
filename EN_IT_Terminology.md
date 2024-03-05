### 1. Web 1.0 vs Web 2.0 vs Web 3.0

The evolution of the Internet through Web 1.0, Web 2.0, and Web 3.0 represents distinct phases with unique characteristics and technologies. These stages reflect changes in how the Internet is used and its underlying technologies.

#### Web 1.0

- Web 1.0, prevalent in the 1990s, is the early stage of the Internet primarily designed for information retrieval. This phase of the web was more about users accessing and consuming data.
- Often referred to as the "read-only" web, Web 1.0 lacked the rich formatting, visuals, interactive elements, and user-generated content that characterize later web versions.

#### Web 2.0

- Emerging in the early 2000s, Web 2.0 represents the social phase of the Internet. It shifted the focus towards participation, collaboration, and content creation by users.
- Known as the "participative social web," Web 2.0 is characterized by the growth of social networks, blogs, and user-generated content, transforming users from passive consumers to active participants.

#### Web 3.0

- Web 3.0, still evolving and not yet fully defined, is the latest phase of the Internet. It builds upon decentralized networks and blockchain technology.
- The foundations of Web 3.0 are decentralization, openness, and

---

### 2. Git

**Git** is a distributed version control system widely used for source code management in software development. This system allows multiple developers to work on a project simultaneously without interfering with each other. Git tracks file changes and coordinates collaboration between multiple contributors. It integrates functions such as branch creation, merging, and reverting to help manage various versions of a project efficiently and maintain a systematic change history.

#### Main Functions

- **Distributed Architecture**:
  - Each developer has a complete copy of the entire repository and its history, supporting offline work and redundancy.

- **Branches and Merges**:
  - Facilitates easy creation and merging of branches for experimenting with new features or fixing bugs.

- **Staging Area**:
  - A unique concept where changes are first staged before being committed to the repository history.

- **Efficiency**:
  - Git is optimized for performance and adept at handling large projects.

- **Data Integrity**:
  - All changes are trackable and searchable through checksums.

#### Git Basic Terminology

- **Working Directory**:
  - The directory where the currently worked-on files are located.

- **Staging Area**:
  - An area where changes are temporarily gathered before being committed.

- **Repository**:
  - The place where all versions and history of the project are stored.

- **Commit**:
  - A process where changes in the staging area are permanently recorded in the repository.

- **Branch**:
  - A means for separating and managing tasks.

- **Merge**:
  - The process of combining two or more branches into one.

#### Differences Between Git and GitHub

- **Git**:
  - A version control system for managing the change history of source code.

- **GitHub**:
  - A web service that hosts projects using Git, providing additional features like collaboration, issue tracking, and code review.

#### Git Commands

```bash
# Initialize a new Git repository
git init

# Check the status of the repository
git status

# Add files to the staging area
git add <filename>
git add .  # Add all changes

# Commit changes with a message
git commit -m "commit message"

# Push changes to the remote repository
git push

# View commit history
git log

# Compare staged changes with the last commit
git diff --staged

# Create a new tag
git tag <tag-name>

# Delete a tag locally
git tag --delete <tag-name>

# Delete a tag from the remote repository
git push origin --delete <tag-name>

# Push tags to the remote repository
git push --tags

# List all tags
git tag

# Clone a repository
git clone <repository-url>

# Fetch changes from the remote repository
git fetch

# Merge changes from a remote branch
git merge <branch-name>

# Pull changes from the remote repository (fetch + merge)
git pull

# Check the status of branches (local and remote)
git branch -a

# Create a new branch
git branch <new-branch-name>

# Switch to a different branch
git checkout <branch-name>

# Create and switch to a new branch
git checkout -b <new-branch-name>

# Stash changes in the working directory
git stash

# Apply stashed changes
git stash pop

# Show remote repositories
git remote -v

# Add a new remote repository
git remote add <remote-name> <repository-url>

# Remove a remote repository
git remote remove <remote-name>

# Show changes not yet staged
git diff
```

#### Git Branch Creation and Merging Process
This demonstrates the workflow in which a feature branch is created from the master branch. Changes are applied and committed to the feature branch and then merged back into the master branch to implement new features or updates.
![Git Branch Creation and Merging Process](./img/Git_branch_merge.png)

---

### 3. Appliance
The term "**Appliance**" generally refers to a specialized hardware or software package that is pre-configured and optimized to perform a specific purpose or function. In the IT field, appliances are typically used to refer to devices or software designed to efficiently perform specific tasks, such as network appliances, storage appliances, and virtual appliances.

#### Network Appliance
A network appliance is a hardware device specially manufactured to provide functions such as network management, security, and communication. This includes firewalls, routers, switches, VPN devices, and load balancers. These devices play an essential role in optimizing network performance and protecting the network from security threats.

#### Storage Appliance
A storage appliance is a hardware device aimed at data storage and management. Devices like **NAS (Network Attached Storage)** or **SAN (Storage Area Network)** equipment are designed to effectively store, share, and backup vast amounts of data.

#### Virtual Appliance
A virtual appliance is a form of software appliance that consists of a pre-configured virtual machine image designed to run specific software or services. This allows users to deploy and run software easily without complex installation processes. Examples include backup solutions, security systems, and network management tools in virtualized environments.

#### Advantages of Appliances
- **Ease of Use**: Appliances are optimized for specific tasks, making installation and configuration simple and user-friendly.
- **Performance**: Being optimized to perform specific functions, appliances offer high performance in handling related tasks.
- **Ease of Management**: Typically, they come with an integrated management interface, making management straightforward.
- **Security**: Many appliances have built-in security features, enhancing data protection and network security.

---

### 4. Agile Framework
The **Agile Framework** is a methodology designed for project management and software development that enables rapid and flexible response to change. 

Unlike the traditional waterfall model, Agile involves iterative and incremental processes of planning, development, and deployment, aiming for continuous customer feedback and product improvement. This approach facilitates proactive adaptation to changes in customer requirements and market conditions, and the delivery of better products.

#### Core Values of Agile (Agile Manifesto)
Agile methodology is based on four core values:
- Individuals and interactions over processes and tools
- Working software over comprehensive documentation
- Customer collaboration over contract negotiation
- Responding to change over following a plan

#### Major Agile Frameworks
Several frameworks exist within Agile methodology, each offering different approaches and techniques.
- **Scrum**: One of the most widely used Agile frameworks, Scrum is structured around fixed periods (sprints) during which teams collaborate to achieve their goals.
- **Kanban**: A methodology that visualizes the flow of work to limit the amount of work in progress, thereby enhancing efficiency.
- **Extreme Programming (XP)**: Focuses on maximizing customer satisfaction through rapid feedback, continuous improvement, technical excellence, and good design.
- **Lean Software Development**: Based on principles of minimizing waste and focusing on value creation.

---

### 5. Scrum
**Scrum** is an **Agile Framework** widely used for managing complex software development projects. It divides the development process into short cycles (usually between 2 to 4 weeks, known as sprints), facilitating continuous improvement and flexible response to requirements. Scrum helps teams focus on clear objectives and quickly adapt to change.

#### Key Components of Scrum
- **Scrum Team**: Comprises the Product Owner, Scrum Master, and Development Team.
  - **Product Owner**: Manages the product backlog and maximizes the value of the product.
  - **Scrum Master**: Supports the Scrum Team in following the Scrum process smoothly.
  - **Development Team**: Performs the actual work on the product. They are autonomous and cross-functional.
- **Sprint**: The core time-box of Scrum, during which the team focuses on delivering new product increments.
- **Daily Scrum**: A short daily meeting where team members discuss their work for the day and share obstacles.
- **Sprint Planning Meeting**: Conducted at the start of a sprint, where the team decides on the items to work on during the next sprint.
- **Sprint Review**: Held at the end of a sprint to review the product increment. This meeting gathers feedback and helps adjust plans for the next sprint.
- **Sprint Retrospective**: Conducted after the Sprint Review, where the team reflects on the process and identifies improvements.

---

### 6. API (Application Programming Interface)
The **API (Application Programming Interface)** is an agreement or interface that enables interaction between various software applications, systems, and libraries. 

APIs allow one program to access the functionalities or data of another program, enabling developers to utilize complex functions without having to implement them from scratch. They are a crucial tool in software development, making it easier and more efficient to use complex functions and services.

#### Main Functions and Purposes of APIs
- **Reusability**: APIs allow developers to reuse existing functionalities, which can save development time and costs.
- **Modularity**: Using APIs enables software to be designed in a modular way, making maintenance and updates easier.
- **Integration and Interoperability**: They facilitate the integration between different applications, systems, and services, enhancing interoperability among systems that use diverse technologies.
- **Security**: APIs enable control over data and function access, and allow the application of security rules and policies.

#### Types of APIs
- **Web APIs**: These are APIs that use the HTTP protocol to interact with web services, including REST (Representational State Transfer), SOAP (Simple Object Access Protocol), and GraphQL.
- **Library-based APIs**: These are APIs specialized for a particular programming language or platform, used by developers to implement specific functionalities.
- **Hardware APIs**: These are APIs for interacting with hardware, allowing access to hardware functionalities at the operating system or driver level.

#### Examples of API Usage
- **Social Media Integration**: Using social media services' APIs, websites or applications can provide functionalities like user authentication and content sharing.
- **Mapping Services**: With the Google Maps API, websites or mobile apps can display maps and offer location-based services.
- **Payment Systems**: Online payment functionalities can be easily integrated using APIs from services like PayPal or Stripe.

---