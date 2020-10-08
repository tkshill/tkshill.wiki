# Day 1. How to create automated alerts in Windows Server 2008 R2

*This is the first entry in my my [A-52 Series]() series where I do 52 distinct automation projects in 52 days!*

## Context 
One of our clients has an old [Windows 2008 R2[(https://en.wikipedia.org/wiki/Windows_Server_2008_R2) virtual server that we need to remote into once every few weeks to run some queries against their SQL Server database. Unfortunately, their OS license expired a long time ago so the server only allows us access for One hour before the session expires and it automatically shuts down. This isn't necessarily a huge issue but it is annoying to have to try to remember to check the time in the middle of work. External alarms and apps are not much better since we need to remember to _activate_ these apps whenever we log into the system (this happens on an ad-hoc basis).

## Proposed Solution
After doing a little research on the best way to implement this, I ultimately decided to create the script using [Windows PowerShell](https://en.wikipedia.org/wiki/PowerShell). I'd like to say there are deep technical reasons for this decision but it ultimately came down to the fact that *PowerShell was already there!* Not having to install anything is great! Like, really great. In fact, I think it's fair to say that about _ninety percent of my headaches as a developer are installation and configuration._ Learning when and when not to use native tools is a really important skill for software engineers, and decisions here can increase or reduce your workload by an order of magnitude. So while I had contemplated using [F#](https://fsharp.org/) for this, - I absolutely adore the language and it's my go to for almost everything Windows related - it felt like a lot to install [.Net Core](https://docs.microsoft.com/en-us/dotnet/core/introduction) and create a whole .fsx file for an alert.

So with that sorted, the next idea we had to resolve what what exactly would our script do, and what would be handled by the [Windows Task Scheduler](https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page?redirectedfrom=MSDN).

The Task Scheduler (not to be confused with the Task _Manager_) is your one stop shop for all scheduling on the Windows platform, and it lets you set behaviour and timing for several programs, both native and custom, on your system. However, the settings are a little primitive, and our goal (get an alert 50 minutes after the system starts) isn't actually configurable on the task scheduler. So we're going to do the next best thing and just have the script wait for 50 minutes and then send the alert. 

To summarize that all in bullet point form, we're going to:
- write a powershell script that waits for 50 minutes then alerts the user that the system will shut down soon
- Use the Task scheduler to make that script run as soon as the user logs in

Sounds simple enough right? Let's see how we can make it work.

## Implementation
So let's talk about
