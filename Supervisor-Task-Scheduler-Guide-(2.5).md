
<img width="2726" height="557" alt="image" src="https://github.com/user-attachments/assets/c1b32b4c-af82-425a-8070-ebc2b5c70087" />


```
[program:scheduler]
directory=/var/www/MISP
command=/var/www/MISP/app/Console/cake scheduler_worker
process_name=%(program_name)s_%(process_num)02d
numprocs=1
autostart=false
autorestart=true
redirect_stderr=false
stderr_logfile=/var/www/MISP/app/tmp/logs/misp-workers-errors.log
stdout_logfile=/var/www/MISP/app/tmp/logs/misp-workers.log
user=www-data
```