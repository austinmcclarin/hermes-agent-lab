# My Hermes Agent lab

When I first got Hermes running, I wasn’t sure which tasks I wanted to hand over to an agent. I started with two things I already understood well enough to review myself — an SSH configuration and my Homepage dashboard.

The most useful experiment came later. I asked Hermes to send me the top five New York Times stories on Telegram. The headlines showed up in my terminal, but my phone stayed quiet.

## Where delivery broke down

I checked the gateway and sent a test message directly to Telegram. It arrived. That narrowed the problem down to what the agent had done with the headlines. It had drafted a message in the command-line session without calling the messaging tool.

The scheduled job had a second problem. It depended on a web toolset that wasn’t working reliably in my environment. I switched the job to retrieve the Top Stories RSS feed directly and parse the XML with Python. The job selects five stories, formats the message and sends it to Telegram.

| Test I ran | What I confirmed |
| --- | --- |
| Send a direct Telegram message | The configured destination could receive messages. |
| Fetch and send the current headlines | The stories reached Telegram outside the terminal session. |
| Trigger the scheduled job manually | The revised job completed successfully when invoked through the scheduler. |

That last test covered one manual invocation. I’d want a history of unattended runs before drawing conclusions about long-term reliability.

[Read the Telegram workflow and validation notes](setup/nyt-telegram-cron-setup-post.md)

## What I learned from my first two sessions

**SSH configuration review.** I asked Hermes to draft a hardened configuration for me to review. Some settings were familiar. Others gave me a reason to look up what they controlled before deciding whether they belonged on my machines.

**Homepage configuration.** I learned how to use filesystem access control lists to give the agent read access to the files it needed. The revised dashboard didn’t justify the setup time for me. Learning how to limit that access was the part I kept.

I now start by deciding what an agent needs permission to do and how I’ll check the result. For the news workflow, that meant looking for the message in Telegram.

[Installation notes](setup/install.md) · [First startup](images/hermes-startup.png) · [Session journal](SESSIONS.md)
