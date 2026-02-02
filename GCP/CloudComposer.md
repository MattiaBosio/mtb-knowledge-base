# Cloud Composer

**Cloud Composer** is a fully managed workflow orchestration service, enabling you to create, schedule, monitor, and manage workflow pipelines that span across clouds and on-premises data centers.

Cloud Composer is built on the popular **Apache Airflow** open source project and operates using the Python programming language.
By using Cloud Composer instead of a local instance of Apache Airflow, you can benefit from the best of Airflow with no installation or management overhead. Cloud Composer helps you create managed Airflow environments quickly and use Airflow-native tools, such as the powerful Airflow web interface and command-line tools, so you can focus on your workflows and not your infrastructure.

## Airflow and Airflow DAGs (workflows)

In data analytics, a workflow represents a series of tasks for ingesting, transforming, analyzing, or utilizing data. In Airflow, workflows are created using DAGs, or "Directed Acyclic Graphs".

A DAG is a collection of tasks that you want to schedule and run, organized in a way that reflects their relationships and dependencies. DAGs are created in Python files, which define the DAG structure using code. The DAG's purpose is to ensure that each task is executed at the right time and in the right order.

Each task in a DAG can represent almost anything—for example, one task might perform any of the following functions: Preparing data for ingestion, Monitoring an API, Sending an email, Running a pipeline, etc. 
In addition to running a DAG on a schedule, you can trigger DAGs manually or in response to events, such as changes in a Cloud Storage bucket

## Cloud Composer environment

Cloud Composer environments are self-contained Airflow deployments based on **Google Kubernetes Engine**. They work with other Google Cloud services using connectors built into Airflow. You can create one or more environments in a single Google Cloud project, in any supported region.

Cloud Composer provisions Google Cloud services that run your workflows and all Airflow components. The main components of an environment are:

- **GKE cluster**: Airflow components such as Airflow schedulers, triggerers, and workers run as GKE workloads in a single cluster created for your environment, and are responsible for processing and executing DAGs. The cluster also hosts other Cloud Composer components like Composer Agent and Airflow Monitoring, which help manage the Cloud Composer environment, gather logs to store in Cloud Logging, and gather metrics to upload to Cloud Monitoring.
- **Airflow web server**: The web server runs the Apache Airflow UI.
- **Airflow database**: The database holds the Apache Airflow metadata.
- **Cloud Storage bucket**: Cloud Composer associates a Cloud Storage bucket with your environment. This bucket, also called environment's bucket, stores the DAGs, logs, custom plugins, and data for the environment. For more information about the environment's bucket see Data stored in Cloud Storage.

## Airflow features in Cloud Composer
When using Cloud Composer, you can manage and use Airflow features such as:

- **Airflow DAGs**: You can add, update, remove, or trigger Airflow DAGs in Google Cloud console or using the native Airflow UI.
- **Airflow configuration options**: You can change Airflow configuration options from default values used by Cloud Composer to custom values. In Cloud Composer, some of the configuration options are blocked, and you cannot change their values.
- **Airflow connections**.
- **Airflow UI**.
- **Airflow CLI**.
- **Custom plugins**: You can install custom Airflow plugins, such as custom, in-house Apache Airflow operators, hooks, sensors, or interfaces, into your Cloud Composer environment.
- **Python dependencies**: You can install Python dependencies from the Python Package Index in your environment or from a private package repository, including Artifact Registry repositories. If the dependencies are not in the package index, you can also use plugins.
- **Logging and monitoring** for DAGs, Airflow components, and Cloud Composer environments:
  - You can view Airflow logs that are associated with single DAG tasks in the Airflow web interface and the logs folder in the environment's bucket.
  - Cloud Monitoring logs and environment metrics for Cloud Composer environments.


## Manage DAGs

### Add or update a DAG

To add or update a DAG, move the Python `.py` file for the DAG to the `/dags` folder in the environment's bucket.

**Important**: Cloud Composer automatically synchronizes the environment's bucket contents to Airflow components of your environment. The synchronization and the following re-parsing of DAGs happen with a delay of approximately 1-2 minutes. This delay depends on the number of files in the `/dags` folder and on the amount of resources available to Airflow components of your environment.

If you update a DAG that has active DAG runs:

- All currently executing tasks finish using the original DAG file.
- All tasks that are scheduled but are not currently running use the updated DAG file.
- All tasks that are no longer present in the updated DAG file are marked as removed.

### Re-parse a DAG
Because DAGs are stored in the environment's bucket, each DAG is synchronized to the DAG processor first, and then the DAG processor parses it with a short delay. If you re-parse a DAG manually, for example, through Airflow UI, then the DAG processor re-parses the current version of the DAG available to it, which might not be the latest version of the DAG that you uploaded to the environment's bucket.

Recommendation is to use on-demand re-parsing only if you encounter long parsing times. For example, this might happen if your environment has a large number of files, or if a long DAG parsing interval is configured in Airflow configuration options.

**Important**: DAG parsing in Cloud Composer happens automatically shortly after the DAG is synchronized to the DAG processor.

### Delete a DAG
To delete a DAG, remove the Python `.py` file for the DAG from the environment's `/dags` folder in your environment's bucket.

**Note**: Deleting a DAG does not remove the DAG metadata from the Airflow UI.

## Structuring an Airflow DAG

An Airflow DAG is defined in a Python file and is composed of the following components:

- **DAG definition**
- **Airflow operators**
- **Operator relationships**

### DAG Definition
```python
import datetime

from airflow import models

default_dag_args = {
    # The start_date describes when a DAG is valid / can be run. Set this to a
    # fixed point in time rather than dynamically, since it is evaluated every
    # time a DAG is parsed. See:
    # https://airflow.apache.org/faq.html#what-s-the-deal-with-start-date
    "start_date": datetime.datetime(2018, 1, 1),
}

# Define a DAG (directed acyclic graph) of tasks.
# Any task you create within the context manager is automatically added to the
# DAG object.
with models.DAG(
    "composer_sample_simple_greeting",
    schedule_interval=datetime.timedelta(days=1),
    default_args=default_dag_args,
) as dag:
```

### Operators & Tasks
Airflow Operators describe the work to be done. A task task is a specific instance of an operator.
```python
from airflow.operators.bash import BashOperator
from airflow.operators.python import PythonOperator

    def greeting():
        import logging

        logging.info("Hello World!")

    # An instance of an operator is called a task. In this case, the
    # hello_python task calls the "greeting" Python function.
    hello_python = PythonOperator(task_id="hello", python_callable=greeting)

    # Likewise, the goodbye_bash task calls a Bash script.
    goodbye_bash = BashOperator(task_id="bye", bash_command="echo Goodbye.")
```

### Tasks relationships
Task relationships describe the order in which the work must be completed.
```python
# Define the order in which the tasks complete by using the >> and <<
# operators. In this example, hello_python executes before goodbye_bash.
hello_python >> goodbye_bash
```

## Operators
An operator represents a unit of work in Airflow. They are the building blocks of your workflows, allowing you to define what tasks will be executed.
All operators derive from the `BaseOperator`, which includes the essential arguments needed to run tasks in Airflow. Some popular operators include the `PythonOperator`, `BashOperator`, and `KubernetesPodOperator`.

### Sensors

Sensors are a special type of Operator that are designed to do exactly one thing - wait for something to occur. It can be time-based, or waiting for a file, or an external event, but all they do is wait until something happens, and then succeed so their downstream tasks can run.

Because they are primarily idle, Sensors have two different modes of running so you can be a bit more efficient about using them:

- **poke (default)**: The Sensor takes up a worker slot for its entire runtime

- **reschedule**: The Sensor takes up a worker slot only when it is checking, and sleeps for a set duration between checks

The poke and reschedule modes can be configured directly when you instantiate the sensor; generally, the trade-off between them is latency. Something that is checking every second should be in poke mode, while something that is checking every minute should be in reschedule mode. Anyhow, reschedule moves the burden from the worker to the scheduler, so the newest mode is `deferrable` that uses neither of them, but a new component called the `Triggerer`.

Much like Operators, Airflow has a large set of pre-built Sensors you can use, both in core Airflow as well as via our providers system.

### Deferrable operators and Triggers

Standard Operators and Sensors take up a full worker slot for the entire time they are running, even if they are idle. For example, if you only have 100 worker slots available to run tasks, and you have 100 Dags waiting on a sensor that’s currently running but idle, then you cannot run anything else - even though your entire Airflow cluster is essentially idle. `reschedule` mode for sensors solves some of this, by allowing sensors to only run at fixed intervals, but it is inflexible and only allows using time as the reason to resume, not other criteria.

This is where `Deferrable Operators` can be used. When it has nothing to do but wait, an operator can suspend itself and free up the worker for other processes by deferring. When an operator defers, execution moves to the `triggerer`, where *the trigger specified by the operator will run*. The trigger can do the polling or waiting required by the operator. Then, when the trigger finishes polling or waiting, it sends a signal for the operator to resume its execution. During the deferred phase of execution, since work has been offloaded to the triggerer, the task no longer occupies a worker slot, and you have more free workload capacity. By default, tasks in a deferred state don’t occupy pool slots. If you would like them to, you can change this by editing the pool in question.

Triggers are small, asynchronous pieces of Python code designed to run in a single Python process. Because they are asynchronous, they can all co-exist efficiently in the triggerer Airflow component.

An overview of how this process works:

- A task instance (running operator) reaches a point where it has to wait for other operations or conditions, and defers itself with a trigger tied to an event to resume it. This frees up the worker to run something else.
- The new trigger instance is registered by Airflow, and picked up by a triggerer process.
- The trigger runs until it fires, at which point its source task is re-scheduled by the scheduler.
- The scheduler queues the task to resume on a worker node.


## Tasks
To use an operator, you must instantiate it as a task. Tasks dictate how the operator will perform its work within the Dag’s context.
The `task_id` serves as a unique identifier for each task.

The precedence for task arguments is as follows:
1. Explicitly passed arguments
2. Values from the default_args dictionary
3. The operator’s default values, if available

## Taskflow API

The TaskFlow API is designed to make your code simpler, cleaner, and easier to maintain. You write plain Python functions, decorate them, and Airflow handles the rest — including task creation, dependency wiring, and passing data between tasks.
Think of TaskFlow as the "brain" (logic and data flow) and Operators as the "brawn" (heavy lifting in external systems).
While TaskFlow is a newer way to write Airflow code, it is almost always used in tandem with traditional Operators in a professional GCP environment.

| Feature | TaskFlow API (@task) | Classic Operators (BigQueryOperator, etc.) |
|---------|----------------------|--------------------------------------------|
| Style | Functional Python code. | Class-based configuration. |
| Data Passing | Uses function returns/arguments (Implicit XCom). | Uses xcom_pull and xcom_push (Explicit). |
| Best For | Logic, small data parsing, branching, and "gluing" tasks. | Heavy lifting, interacting with GCP services, and external APIs. |
| Environment | Runs directly on the Composer Worker. | Often triggers a job outside the worker (e.g., in BigQuery). |

### When to avoid Python-only logic
In Cloud Composer, there is a specific concept called "The Worker". If you write a TaskFlow function that tries to process a 10GB CSV file in memory using Pandas:

- The Worker's memory will spike.
- GKE (the underlying engine) will kill the pod.
- Your DAG will fail with a "Zombie Task" error.

The Best Practice: Use TaskFlow for logic and control (e.g., "If today is Monday, run the weekly report"), but use External Operators for the heavy lifting (e.g., BigQuery, Dataflow, or Cloud Batch).