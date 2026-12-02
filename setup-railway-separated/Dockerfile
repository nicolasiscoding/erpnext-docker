# Pinned (tag + digest) to the frappe 16.53.0 / erpnext 16.52.1 build the site is migrated to.
# A floating tag (version-16-latest) silently upgrades code on any rebuild while the DB schema
# stays behind -> 500s ("Unknown column ..."). To upgrade: bump tag+digest, deploy, then run
# `bench --site <site> migrate` (backup first).
FROM thspacecode/erpnext-docker:16-F53.0_E52.1@sha256:1dfea2d22b77af0215d88df9dcab6710af8c39d854282b84392522c142a74ada

USER root

# nginx runs as www-data and must traverse /home/frappe to serve sites/ and built_sites/assets.
# Newer base images ship /home/frappe as 770 -> nginx gets EACCES -> /assets 404 and / 500.
RUN chmod o+x /home/frappe

RUN apt-get update \
    && apt-get install -y -q \
    # [fix] "debconf: delaying package configuration, since apt-utils is not installed"
    apt-utils \
    # [fix] "debconf: unable to initialize frontend: Dialog"
    # https://github.com/moby/moby/issues/27988
    && echo "debconf debconf/frontend select Noninteractive" | debconf-set-selections \
    ###############################################
    # add sudo
    ###############################################
    && apt-get install -y -q sudo \
    && echo "frappe ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers \
    ###############################################
    # add supervisor
    ###############################################
    && apt-get install -y -q \
    supervisor \
    nginx \
    ###############################################
    # clean-up
    ###############################################
    && apt-get autoremove --purge -y \
    && apt-get clean -y \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /tmp/*

# copy built_sites from sites
RUN mkdir -p /home/frappe/frappe-bench/built_sites \
    && cp -r /home/frappe/frappe-bench/sites/assets /home/frappe/frappe-bench/built_sites/assets \
    && cp /home/frappe/frappe-bench/sites/apps.json /home/frappe/frappe-bench/built_sites/apps.json \
    && cp /home/frappe/frappe-bench/sites/apps.txt /home/frappe/frappe-bench/built_sites/apps.txt \
    && chown -R frappe:frappe /home/frappe/frappe-bench/built_sites

# copy template
COPY ./template/temp_nginx.conf /home/frappe/temp_nginx.conf
COPY ./template/temp_supervisor.conf /home/frappe/temp_supervisor.conf

# copy script
COPY --chown=frappe --chmod=0755 ./script/railway-setup.sh /home/frappe/frappe-bench/railway-setup.sh
COPY --chown=frappe --chmod=0755 ./script/railway-entrypoint.sh /usr/local/bin/railway-entrypoint.sh
COPY --chown=frappe --chmod=0755 ./script/railway-cmd.sh /usr/local/bin/railway-cmd.sh

USER root

ENTRYPOINT ["/usr/local/bin/railway-entrypoint.sh"]
CMD ["/usr/local/bin/railway-cmd.sh"]

EXPOSE 80
