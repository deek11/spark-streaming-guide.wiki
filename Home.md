Welcome to the spark-streaming-guide wiki!
`<h1>Basics </h1>
<p>
  <br/>
</p>
<ul>
  <li>
    <a href="https://www.informit.com/articles/article.aspx?p=2928186">How Applications are Executed on a Spark Cluster</a>
  </li>
  <li>
    <a href="https://www.freecodecamp.org/news/deep-dive-into-spark-internals-and-architecture-f6e32045393b/">Deep-dive into Spark internals and architecture</a>
  </li>
  <li>
    <a href="https://jaceklaskowski.gitbooks.io/spark-streaming/">Spark Streaming</a>
  </li>
  <li>Spark Programming<ul>
      <li>
        <a href="https://spark.apache.org/docs/2.2.0/rdd-programming-guide.html#understanding-closures-a-nameclosureslinka">Understanding Closures</a>
      </li>
      <li>
        <a href="https://spark.apache.org/docs/2.2.0/rdd-programming-guide.html#broadcast-variables">Broadcast Variables</a>
      </li>
    </ul>
  </li>
  <li>
    <a href="https://spark.apache.org/docs/latest/tuning.html">Spark Tuning</a>
  </li>
  <li>
    <a href="https://spark.apache.org/docs/latest/tuning.html#memory-management-overview">Spark Memory Management</a>
  </li>
  <li>
    <a href="https://spark.apache.org/docs/latest/monitoring.html">Spark Monitoring</a>
  </li>
  <li>
    <a href="http://spark.apache.org/docs/latest/running-on-yarn.html">Running Spark on YARN</a>
  </li>
  <li>
    <a href="https://spark.apache.org/docs/latest/configuration.html#spark-streaming">Spark Streaming Configuration</a>
  </li>
  <li>
    <a href="https://blog.cloudera.com/how-to-tune-your-apache-spark-jobs-part-2/#:~:text=The%20cores%20property%20controls%20the,tasks%20at%20the%20same%20time.">Executor Memory and Parallelism</a>
    <br/>
    <br/>
    <br/>
  </li>
</ul>
<h1>Common Issues </h1>
<table class="wrapped fixed-table">
  <colgroup>
    <col style="width: 30.0px;"/>
    <col style="width: 248.0px;"/>
    <col style="width: 501.0px;"/>
    <col style="width: 363.0px;"/>
    <col style="width: 411.0px;"/>
  </colgroup>
  <tbody>
    <tr>
      <th class="numberingColumn">
        <br/>
      </th>
      <th>Issue</th>
      <th colspan="1">Details</th>
      <th>Fix</th>
      <th>Reference</th>
    </tr>
    <tr>
      <td class="numberingColumn">1</td>
      <td>
        <p class="grid--cell fs-headline1 fl1 ow-break-word mb8">Spark Streaming failed executor tasks</p>
      </td>
      <td colspan="1">
        <p>Spark DAGScheduler builds stages of task and submit task to TaskScheduler to run the task. TaskScheduler launch the task on executors and re-run the failed task into different executors and reports to DAGScheduler. You can control the number of times, task to be retried before it gives up using spark.task.maxFailures.</p>
        <p>
          <br/>
        </p>
      </td>
      <td>
        <p>
          <span style="color: rgb(0,51,102);">
            <span>For long-running jobs you could consider to boost maximum number of task failures before giving up the job. By default tasks will be retried 4 times and then job fails. </span>
          </span>
        </p>
        <ul>
          <li>
            <span style="color: rgb(153,51,0);">spark.task.maxFailures=8</span>
          </li>
        </ul>
      </td>
      <td>
        <p>
          <a href="https://stackoverflow.com/questions/40195309/spark-streaming-failed-executor-tasks">https://stackoverflow.com/questions/40195309/spark-streaming-failed-executor-tasks</a>
        </p>
        <p>
          <a href="http://mkuthan.github.io/blog/2016/09/30/spark-streaming-on-yarn/">http://mkuthan.github.io/blog/2016/09/30/spark-streaming-on-yarn/</a>
        </p>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">2</td>
      <td colspan="1">
        <p>OutOfMemory Error</p>
        <ul>
          <li>Driver Level</li>
          <li>Executor Level</li>
          <li>Node Manager Level</li>
        </ul>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <p>
          <a href="https://spark.apache.org/docs/latest/tuning.html#memory-management-overview">Spark Tuning - Memory Management 1</a>
        </p>
        <p>
          <a href="https://unraveldata.com/common-reasons-spark-applications-slow-fail-part-1/">Spark Tuning - Memory Management 2</a>
        </p>
        <p>
          <a href="https://spark.apache.org/docs/latest/configuration.html#application-properties">Memory Configuration 1</a>
        </p>
        <p>
          <a href="https://spark.apache.org/docs/latest/configuration.html#memory-management">Memory Configuration 2</a>
        </p>
        <p>
          <br/>
        </p>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">3</td>
      <td colspan="1">Excessive Garbage Collection</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <a href="https://unraveldata.com/common-failures-slowdowns-part-ii/">Spark Tuning - Garbage Collection</a>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">4</td>
      <td colspan="1">WebUI consuming Driver Heap space</td>
      <td colspan="1">
        <p>Apart from creating the RDDs and co-ordinating the execution of tasks within the different stages of a Job, the driver is also responsible for running the web-ui on 4040 port. The Web ui is used for monitoring the Spark job. For long running jobs, we should limit the data being shown on web-ui to avoid memory consumption.</p>
      </td>
      <td colspan="1">
        <p>The default SparkUI values are much larger than needed. After setting them down to 1/20th of the default values, the system runs stably for 24 hours with no increase in heap usage over that time.For clarity, the values that were edited were:</p>
        <ul>
          <li>
            <span style="color: rgb(153,51,0);">spark.ui.retainedJobs=50</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.ui.retainedStages=50</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.ui.retainedTasks=500</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.worker.ui.retainedExecutors=50</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.worker.ui.retainedDrivers=50</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.sql.ui.retainedExecutions=50</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.streaming.ui.retainedBatches=50</span>
          </li>
        </ul>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn">5</td>
      <td>
        <p>Jobs stuck in the Spark UI without any progress. This complicates identifying which are the active jobs/stages versus the dead jobs/stages.</p>
      </td>
      <td colspan="1">
        <div class="content-wrapper">
          <p>Whenever there are too many concurrent jobs running on a cluster, there is a chance that the Spark internal <code class="docutils literal notranslate">
              <span class="pre">eventListenerBus</span>
            </code> drops events. These events are used to track job progress in the Spark UI. Whenever the event listener drops events you start seeing dead jobs/stages in Spark UI, which never finish. The jobs are actually finished but not shown as completed in the Spark UI.</p>
          <p>You observe the following traces in driver logs:</p>
          <ac:structured-macro ac:macro-id="51456cdf-d9da-41a7-b867-423cceddd365" ac:name="code" ac:schema-version="1">
            <ac:plain-text-body><![CDATA[18/01/25 06:37:32 WARN LiveListenerBus: 
Dropped 5044 SparkListenerEvents since Thu Jan 25 06:36:32 UTC 2018]]></ac:plain-text-body>
          </ac:structured-macro>
        </div>
      </td>
      <td>There is no way to remove dead jobs from the Spark UI without restarting the cluster. </td>
      <td>
        <a href="https://kb.databricks.com/jobs/active-vs-dead-jobs.html">Active v/s Dead Jobs</a>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">6</td>
      <td colspan="1">
        <p>Spark Streaming - Input Rate is too high to process within the batch interval</p>
        <p>
          <br/>
        </p>
        <p>
          <br/>
        </p>
      </td>
      <td colspan="1">
        <span>Spark Steaming ingests data through receivers at the rate of producer (or a user configured rate limit) when the processing time for a batch is longer than the batch interval the system is un-stable, data queues up, exhaust resources and fails with out of memory(aka OOM) error.</span>
      </td>
      <td colspan="1">
        <p>
          <span>Use Backpressure - For each batch completed, estimate a new rate based on previous batch processing and scheduling delay.</span>
        </p>
        <p>
          <span style="color: rgb(29,31,34);">This enables the Spark Streaming to control the receiving rate based on the current batch scheduling delays and processing times so that the system receives only as fast as the system can process. Internally, this dynamically sets the maximum receiving rate of receivers. Backpressure rate is upper bounded by the maxRatePerPartition.</span>
        </p>
        <ul>
          <li>
            <span style="color: rgb(153,51,0);">spark.streaming.backpressure.initialRate=1</span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.streaming.backpressure.enabled=true<br class="_mce_tagged_br"/>
            </span>
          </li>
          <li>
            <span style="color: rgb(153,51,0);">spark.streaming.kafka.maxRatePerPartition=3<br/>
            </span>
          </li>
        </ul>
        <p>
          <br/>
        </p>
      </td>
      <td colspan="1">
        <a href="https://www.linkedin.com/pulse/short-note-spark-streaming-backpressure-ram-ghadiyaram/">Spark Streaming - Backpressure</a>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">7</td>
      <td colspan="1">
        <span style="color: rgb(29,31,34);">Every SparkContext launches a web UI, by default on port 4040, that displays useful information about the application.</span>
      </td>
      <td colspan="1">
        <span style="color: rgb(29,31,34);">Note that this information is only available for the duration of the application by default. To view the web UI after the fact, set </span>
        <code>spark.eventLog.enabled</code>
        <span style="color: rgb(29,31,34);"> to true before starting the application. This configures Spark to log Spark events that encode the information displayed in the UI to persisted storage.</span>
      </td>
      <td colspan="1">Set <span style="color: rgb(68,68,68);">spark.eventLog.enabled=true</span>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
  </tbody>
</table>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<p>
  <u>
    <br/>
  </u>
</p>
`