The option to “Launch slave agents via Java Web Start” is missing from new node configuration, how can I add it to the options menu?

Sol)You have to enable the TCP port of JNLP agents to enable this option for slaves.

Manage Jenkins > Configure Global Security > TCP port for JNLP agents

2)Jenkins will not use localhost for webhooks in jenkins github inetgration.
to work download below software :https://ngrok.com/download