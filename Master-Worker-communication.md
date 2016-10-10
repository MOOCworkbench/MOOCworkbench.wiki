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

The use of a REST API has several advantages. It is simple to use, as it only contains four verbs, and fits well because of the relative simple operations the master and worker have to perform in their communication. Also, it is future-proof, as it allows anyone to rebuild a better worker and integrate seamlessly with this API.

On the master Django web app, a Worker model will represent the available workers. It contains the fields `status`, `last_ping` to show when the last form of communication was between the master and worker, `location` the IP or FQDN for where to reach the worker and `communication_key` for secure communications. 

This model will be mirrored on the Worker-side, and both sides will use a HTTP REST API for getting and setting. It is important, however, that only one of the two performs a `post`. So, in this case, it seems most logical to have the Worker `post` data about itself to the master, such as the current status and the location.

![Models on Master and Worker](https://jochemdegoede.stackstorage.com/index.php/apps/files_sharing/ajax/publicpreview.php?x=1704&y=902&a=true&file=Master-Worker%2520classes.png&t=MzcYGVRvSVZdaeF&scalingup=0) 

#### Adding a new worker
Adding a new worker, will work as follows:
- As soon as the Worker is started, it performs a `POST` to the master with its name, which is randomly generated, its location, its status, which initially will be `Available` and the generated communication key.
- The master stores this data unedited in the database.

#### Status report
The workers will have to let the master know that they are still available, as well as their current status and progress on an experiment, if applicable. To accomplish this, the Worker model is simply kept up to date with the current status when an event happens, for example change to `Busy` when running an experiment. On each status report, the Worker model is patched to the master, which automatically contains the newest available status information.

In case three status report are not received on time, the master marks the worker as `Unavailable` and will not send it any experiment jobs until a new status report is received.

![Worker missing](https://jochemdegoede.stackstorage.com/index.php/apps/files_sharing/ajax/publicpreview.php?x=1704&y=953&a=true&file=Worker%2520disappearing.png&t=ypF9Vd5X5iydYYg&scalingup=0)

#### Submitting an experiment
In order to submit an experiment to the worker, the master will send a `post` for the ExperimentRun model, which will be mirrored on both the master and the worker, and which contains all the required information for running the code. 

The ExperimentRun model consists of the following fields: `experiment_id` for the ID on the Master side, `worker_id` for the ID on the worker side, `status` for the current status of the experiment, `created`, `owner`, `selected_worker`, `git_repo_url` and `output` (str).

The master submits the job as follows:
- Upon submitting a job to run by a researcher, the master finds workers with the status `Available`. 
- A suitable worker is chosen and the new ExperimentRun object is `posted` to the worker

The worker saves the new model and immediately after saving starts execution of the experiment:
- The relevant git repository from either gitolite or GitHub is cloned. For the latter, the token is encapsulated into the `git_repo_url` field so that the worker has the rights to clone the repository, in case it is a private repo. This is not required for a public repository.

![Submitting a new experiment - sequence diagram](https://jochemdegoede.stackstorage.com/index.php/apps/files_sharing/ajax/publicpreview.php?x=1704&y=953&a=true&file=Sequence%2520diagram%2520gitolite%2520success.png&t=F8yfGT03uTC5BsF&scalingup=0)

#### Cancelling an already running experiment
In case the researcher or any of the system administrators wish to cancel an already running experiment, than this can be achieved by the Master by patching the updated ExperimentRun model to the Worker. The Worker checks on each `patch` if the status has changed to `Cancelled`. If this is the case, the Worker will cancel the run, if applicable.

### Status choices
For the Worker, the following Status choices are possible:
```
    AVAILABLE = 'AV'
    NOT_AVAILABLE = 'NO'
    BUSY = 'BU'
    UNKNOWN = 'UN' 
    DOWN = 'DO' 
    ERROR = 'ER' 
```

For the ExperimentRun, the following Status choices are possible:
```
    CREATED = 'CR'
    RUNNING = 'RU'
    SUCCESS = 'SU'
    ERROR = 'ER'
    CANCELLED = 'CA'
```
### Implementation details
The used software on both sides will be implemented with `djangorestframework`, which provides many of the functionalities out of the box that are required for communication between these two entities.

## Verification
The test cases for this part of the system will consist of testing all the main functionalities described in the overview. To verify adherence to the high-level objectives such as fault tolerance and efficiency, a system simulation will be run during which measurements will take place.