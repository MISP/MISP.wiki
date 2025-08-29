
If you see the following error in the **Scheduled Tasks** index, it means your scheduler worker is not running.


<img alt="image" src="https://github.com/user-attachments/assets/0934740f-fd73-472e-a447-93410a5d794c" />

Follow the next steps to configure it.
1. Check the `supervisor` configuration `/etc/supervisor/conf.d/*-workers.conf`, there should be a `scheduler` program defined.
   If the `scheduler` program exists, reload the configuration and restart `supervisor`:
   ```   
   supervisorctl reread
   supervisorctl update
   supervisorctl restart misp-workers:*
   ```
2. Add the new scheduler program to `supervisor` configuration file `/etc/supervisor/conf.d/50-workers.conf`. Make sure to not miss adding the scheduler to the misp-workers group (first 2 lines):
    ```
    [group:misp-workers]
    programs=default,email,cache,prio,update,scheduler

    ...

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
3. Restart supervisor:
   ```   
   supervisorctl reread
   supervisorctl update
   supervisorctl restart misp-workers:*
   ```
4. Check the **Diagnostics -> Workers** page and verify the error is gone in the **Scheduled Tasks** page.
    <img alt="image" src="https://github.com/user-attachments/assets/06008951-e9b0-4024-901e-963663d61059" />

### Troubleshooting
See related issues:
* https://github.com/MISP/MISP/issues/10452