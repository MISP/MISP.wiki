
If you see the following error in the **Scheduled Tasks** index, it means your scheduler worker is not running.
<img alt="image" src="https://github.com/user-attachments/assets/0934740f-fd73-472e-a447-93410a5d794c" />

Follow the next steps to configure it.
1. Check the supervisor configuration
2. Add the new scheduler program configuration:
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
3. Restart supervisor
4. Check the Diagnostics page and verify the error is gone.

