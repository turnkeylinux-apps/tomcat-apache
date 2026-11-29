Tomcat on Apache - Java Servlet and JSP Platform
================================================

`Tomcat`_ is a servlet container that implements the Java Servlet and
the JavaServer Pages (JSP) specifications, and provides a "pure Java"
HTTP web server environment for Java code to run in. Tomcat powers
numerous large-scale, mission-critical web applications across a diverse
range of industries and organizations.

This appliance integrates Tomcat with the Apache web server. When a
fully featured web server is not required, consider using the
`Standalone Tomcat Appliance`_.

This appliance includes all the standard features in `TurnKey Core`_,
and on top of that:

- Tomcat on Apache configurations:
   
   - TurnKey web control panel in /var/lib/tomcat10/webapps/cp

     The default Apache index file (/var/www/index.html) uses javascript
     to redirect the root web page to the control panel::

        window.location = "/cp/"

   - Tomcat 10.1 and all components installed from package management.
   - Using the OpenJDK 21 Java runtime from Debian.
   - Deployed web applications in /var/lib/tomcat10/webapps.
   - TurnKey web control panel in /var/lib/tomcat10/webapps/cp.
   - JSP console output available through the systemd journal.
   - Created Tomcat admin/manager roles and admin user.
   - Use Apache2 Jk loadbalancer connector (performance).
   - JkMounts for admin, manager, host-manager applications
     (convenience).
   - Bind Tomcat AJP connector to localhost (security).
   - Removed Tomcat HTTP connector listener (security).
   - Set system wide Tomcat and Java environment variables.

- Includes MariaDB, a MySQL-compatible database server.
- SSL support out of the box.
- Includes Webmin modules for configuring Apache2 and MariaDB.

After deploying an application, add its context path to
``/etc/tomcat10/mod_jk.conf`` so Apache can serve it. For an application
deployed at ``/example``, add::

    JkMount /example    ajp13_worker
    JkMount /example/*  ajp13_worker

Check the configuration with ``apache2ctl configtest`` and apply it with
``systemctl reload apache2``. Visit ``https://your-server/example/``.

See the `Tomcat on Apache docs`_ for further details.

Credentials *(passwords set at first boot)*
-------------------------------------------

-  Webmin, SSH, MariaDB: username **root**
-  Tomcat administration applications: username **admin**


.. _Tomcat: https://tomcat.apache.org
.. _Standalone Tomcat Appliance: https://www.turnkeylinux.org/tomcat
.. _TurnKey Core: https://www.turnkeylinux.org/core
.. _Tomcat on Apache docs: https://www.turnkeylinux.org/docs/tomcat-apache
