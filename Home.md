Example of init.d script:

```
PIDFILE=/run/webrtc.pid

start() {
        ebegin "Starting webrtc"
                start-stop-daemon --start --quiet --background --make-pidfile \
                --pidfile ${PIDFILE} --user http --group http \
                --exec /usr/bin/webrtc.py -- --turn_server=88.191.151.77:3478 --turn_username=kozea --turn_password=password --host=webrtc.keleos.fr --secret=secret --ssl_cert=/etc/ssl/private/rtc.pem --ssl_key=/etc/ssl/private/rtc.key --ssl_ca=/etc/ssl/private/ssl.crt
        eend $?
}

stop() {
        ebegin "Stopping webrtc"
                start-stop-daemon --stop --quiet --signal 9 \
                --pidfile ${PIDFILE}
        eend $?
}
```