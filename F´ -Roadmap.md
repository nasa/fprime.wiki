This is the current (2026-01-06) F´ roadmap. This represents the current course of the project.

Please feel free to comment on our [roadmap discussion](https://github.com/nasa/fprime/discussions/3082)

## F´ Project Topic Areas

| Area        | Description                                                                                |
|-------------|--------------------------------------------------------------------------------------------|
| Maintenance | Bug fixes, user support, and minor feature development.                                    |
| Training    | Train users in the ways of F Prime and Flight Software Development.                        |         
| Security    | Security practices, security feature development, and security mandates.                   |
| Modeling    | F Prime Prime (FPP) development, and model driven development tooling.                     |
| Platforms   | Support and reference applications for various processor, OS, and avionics architectures.  | 
| Flagship    | Feature development required to support large-scale (flagship) software and missions.      |
| Process     | Tooling and practices needed to expedite the implementation of class-B software processes. |

### Maintenance

F Prime is primarily charged with fixing reported bugs and supporting users. This work is used to improve the user experience, tooling, and processes supporting F Prime in its existing capacity.


| Development Item                                    |
|-----------------------------------------------------|
| Issue triage and resolution                         |
| Technical debt management and reduction             |
| Internal project process and tooling development    |

### Training

Flight software development is a specific skill set. This work is to develop and maintain training in this field.


| Development Item                          |
|-------------------------------------------|
| Maintain F Prime Flight Software Workshop |
| Add Modules of Interest to Workshop       |
| Develop F Prime certification             |


### Security

In a world of growing threats, NASA has made it clear that our software products must be secure. This work is dedicated to enabling F Prime projects to implement security practices with the same ease that F Prime already enables software development.

| Development Item                                    |
|-----------------------------------------------------|
| Standard procedure for cybersecurity                |
| Post-quantum uplink encryption                      |
| Cybersecurity testing                               |
| Deep hardening of framework                         |
| Real time threat detection                          |
| Integration with secure OSes                        |


### Modeling

Core to F Prime development is the use of model driven development techniques. This work is to maintain our domain specific F Prime Prime (FPP) modeling language and expands its used for effectively developing flight software.

| Development Item                                                          |
|---------------------------------------------------------------------------|
| State machines state telemetry                                            |
| C++ autocoding backend for small systems                                  |
| Improved subtopologies with templates and parameters                      |
| Improved support for components that wait for external input.             |
| Custom pattern graph specifiers                                           |
| Visualization of state machines                                           |
| Improved visualization of topologies                                      |
| Command argument validation                                               |
| Unified modeling of space-partitioned software                            |
| Interoperability with other frameworks, such as ROS                       |
| Component development in other languages such as Python and Rust          |


### Platforms

F Prime is designed to run across many different processor, operating system, and avionics architectures. This work maintains a set of support packages, reference deployments, and automated tests for commonly used platforms to ensure their users get of the ground quickly.

| Development Item                       |
|----------------------------------------|
| Baremetal reference project            |
| RISC-V VxWorks reference project       |
| Enhance F Prime Continuous Integration |
| HPSC Linux reference project           |
| Hub reference project                  |
| HPSC VxWorks reference project         |
| cFS reference project                  |
| ROS reference project                  |
| Snapdragon reference project           |
| RISC-V Linux reference project         |
| Tutorial extension development         |
| Representative System Reference        |


### Flagship

F Prime is preparing for use on flagship missions. This work addresses the gaps existing between what flagship missions have to today and what F´ brings to the table.

| Development Item                                             |
|--------------------------------------------------------------|
| Data product management framework extensions and components. |
| File patching                                                |
| Advanced sequencing support with conditionals.               | 
| Telemetry selection criteria                                 |
| CFDP level 1 support.                                        |
| CCSDS link-layer protocol improvements (AOS, USLP, VCs etc.) |
| Uplinked file dispatch, automation, and bundling             |
| Flight software trace AKA "autopsy".                         |
| Recoverable and Non-volatile storage (memory services)       |
| Multi-priority queuing support.                              |
| YAMCS support                                                |


### Process

F Prime prides itself on developing tooling and practices to streamline and support flight software process.  This work is to elevate these tools and processes to target the Class-B process.

| Development Item                              |
|-----------------------------------------------|
| Analyze static analysis results.              |
| Collect and archive test artifacts            |
| SLOC counting tool.                           |
