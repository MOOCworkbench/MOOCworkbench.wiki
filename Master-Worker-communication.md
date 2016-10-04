For the first sprint cycle of two weeks, the communication of the master and worker will be designed and implemented.

## High-level objectives
The job of the master is to manage the experiments, manage the workers and manage the git repositories. In this section, we are interested in the management of the workers. Specifically, it is the job of the master to manage the workers as follows:
- Add new workers as they come online
- Track worker progress and status
- Give jobs to workers to run an experiment
- Track the execution of an experiment

Meanwhile, the worker is responsible for:
- Setting up a suitable code execution environment
- Executing the code
- Cancelling the run upon request of the master
- Sending execution output in realtime to the master
- Sending the final result to the master

This leads to the following high-level objectives for the communication between the master and the worker(s). The communication between both entities should be fast and efficient, as messages will need to be sent in realtime to show the output to the researcher. Communication should also be fault-tolerant, with guaranteed delivery, and be flexible, as many different types of output might be sent by the worker and master.

### Communication design
Based on the high-level objectives, communication between the master and worker will be built using the JSON format over HTTP(S). JSON is efficient, flexible and fast, and the messages will be tunneled over HTTP(S), with which the built in status codes will be used to return success. The MOOC workbench will use a REST API. This allows for resources to be added, updated and deleted using the HTTP methods `post`, `get`, `patch`, `delete`. 

On the master Django web app, a Worker model will represent the available workers. It contains the fields `status`, `last_ping` to show when the last form of communication was between the master and worker, `location` the IP or FQDN for where to reach the worker and `communication_key` for secure communications. 

This model will be mirrored on the Worker-side, and both sides will use a REST API for getting and setting. It is important, however, that only one of the two performs a `post`. So, in this case, it seems most logical to have the Worker `post` data about itself to the master, such as the current status and the location. 

#### Adding a new worker