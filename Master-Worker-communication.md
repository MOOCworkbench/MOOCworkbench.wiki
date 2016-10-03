For the first sprint cycle of two weeks, the communication of the master and worker will be designed and implemented.

## High-level objectives
The job of the master is for managing the experiments, managing the workers and managing the git repositories. In this section, we are interested in the management of the workers. Specifically, it is the job of the master to:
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

This leads to the following high-level objectives for the communication between the master and the worker(s). The communication between both entities should be fast and efficient, as messages will need to be sent in realtime for the output. They also should be fault-tolerant, with guaranteed delivery, and be flexible, as many different types of output might be sent by the worker and master.

### Communication design
Based on the high-level objectives, communication between the master and worker will be using the JSON format over HTTP(S). JSON is efficient, flexible and fast, and the messages will be tunneled over HTTP(S), with which the built in status codes will be used to return success.

