What is a process?

A process is an instance of a running program in the system, including applications and background tasks.



\-Why this matters?
• Not all processes are tied to visible apps
• Windows itself runs many processes



What is a service?

A service is a background process managed by the OS that performs specific system or application functions, often starting automatically.



How did you list them?

I listed services using PowerShell with the Get-Service command, and used pipelines (|) with Where-Object to filter results based on conditions.



What did you stop/start?

I stopped the Print Spooler service, using:

Stop-Service -Name Spooler



Then I started it with:

Start-Service -Name Spooler

