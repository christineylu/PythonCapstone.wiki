# Set of user stories to achieve MVP

# Outcome
An MVP solution that will allow multiple users to play the Quarantine Sneaker Game.

![Design Drawing](file:///Users/christinelu/Pictures/QSneak.png)

# Set of User Stories

[[BIRD-010] - Setup basic SPA web site](https://github.com/robmarano/bird-watcher/wiki/%5BBIRD-010%5D---Setup-basic-SPA-web-site)

# Details

## Hardware and Sensor(s)
**User Story Title**: Sensor(s) used to capture data about the bird's look and sound

**Priority**: [TBD1]

**Level of Effort (LOE) Estimate**: [TBD1loe]

**As a hardware engineer**, **I want** to purchase and setup a cost-effective set of sensors and compute hardware to at least take video or intervaled images of the bird feeder's land pad for the birds,
**So that I** can have data from which to analyze and determine visiting bird.

**AC**

**Given** low-cost and quick to setup needs,

**When** installed,

**Then** video or pictures are sent to a server to be analyzed.

### Sub-tasks
* Procure edge PC
* Procure camera
* Set up PC and Camera
* Connect PC to the cloud
* ...

## Web App
**User Story Title**: Results presented in a secure web app

**Priority**: [TBD2]

**Level of Effort (LOE) Estimate**: [TBD2loe]

**As a software engineer**, **I want** to present the results of the analysis in a simple web app (name/picture of bird type, frequency of visits, etc,

**So that I** can have data from which to analyze and determine visiting bird.

**AC**

**Given** a simple browser,

**When** user logs in,

**Then** results are shown.

# Subtasks
* Decide which client-side MVC system to use (React, Angular, etc)
* Create initial web app project
* Add simple user authentication to project
* ...

## Computer Vision Machine Learning
**User Story Title**: CV Analysis of Bird Images

**Priority**: [TBD3]

**Level of Effort (LOE) Estimate**: [TBD3loe]

**As a software engineer**, **I want** to analyze all the bird images and build an inference model,
**So that I** can identity which bird type has visited the bird feeder.

**AC**

**Given** set of bird images,

**When** motion is detected at the bird feeder,

**Then** the type of visiting bird is identified.

