# UWSN benchmark logs

Main campaign with 90,000 runs over ten sensor counts from 200 to 650, six algorithms, five base station positions, ten topologies and thirty seeds per group. Each run uses 300,000 total fitness evaluations.

The archives contain the raw checkpoints (including tours and convergence history), run CSVs, status files and execution logs. The JupyterLab log archive also contains the 600-sensor convergence pilots and the 400-sensor profiling pilot.

- Worker1 ran 200 and 250 sensors.
- JupyterLab ran 300 through 650 sensors.
- Compare measured runtime within the same host and experimental conditions.
- Extract each archive into a separate directory to retain host-specific logs and manifests.
