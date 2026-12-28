FROM ubuntu:24.04
RUN apt-get update && apt-get install -y curl gnupg rsyslog openssh-server
RUN curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor -o /usr/share/keyrings/wazuh.gpg
RUN echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" > /etc/apt/sources.list.d/wazuh.list
RUN apt-get update && WAZUH_MANAGER=wazuh.manager WAZUH_AGENT_NAME=ubuntu-victim apt-get install -y wazuh-agent=4.14.12-1
RUN mkdir -p /tmp/malware && touch /var/log/auth.log
RUN printf '%s\n' '<ossec_config>' '<localfile><log_format>syslog</log_format><location>/var/log/auth.log</location></localfile>' '<syscheck><directories realtime="yes">/tmp/malware</directories></syscheck>' '</ossec_config>' >> /var/ossec/etc/ossec.conf
CMD rm -f /run/rsyslogd.pid; rsyslogd; service ssh start; /var/ossec/bin/wazuh-control start; tail -F /var/ossec/logs/ossec.log
