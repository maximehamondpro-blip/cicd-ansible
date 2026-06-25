FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    openssh-server \
    python3 \
    sudo \
    && mkdir /var/run/sshd \
    && useradd -m -s /bin/bash ynov \
    && echo 'ynov ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers \
    && mkdir -p /home/ynov/.ssh \
    && chmod 700 /home/ynov/.ssh

COPY authorized_keys /home/ynov/.ssh/authorized_keys
RUN chmod 600 /home/ynov/.ssh/authorized_keys \
    && chown -R ynov:ynov /home/ynov/.ssh

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
