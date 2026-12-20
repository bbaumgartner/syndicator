# Custom n8n image: static ffmpeg/ffprobe + locked community nodes.

FROM mwader/static-ffmpeg:9.1-1@sha256:52d9dd0ea1d6521e6205634f27bb187860b1c5a4bb8f7f1279aded27184ae138 AS ffmpeg

FROM docker.io/n8nio/n8n:2.50.16@sha256:f2531b82433134a65f364167aa6b0e7999475e4b4683a54aedf665aabb75154a

USER root

COPY --from=ffmpeg /ffmpeg /usr/local/bin/ffmpeg
COPY --from=ffmpeg /ffprobe /usr/local/bin/ffprobe

# Seed community packages outside the data volume. The entrypoint copies them
# into /home/node/.n8n/nodes when the lock changes.
WORKDIR /opt/n8n-nodes-seed
COPY package.json package-lock.json ./
COPY patch-ffmpeg-timeout.js /opt/syndicator/patch-ffmpeg-timeout.js
# Community nodes ignore their Timeout setting and always use runFfmpeg's 300s default.
# Ignore install scripts: this image has no compiler, and DHI Alpine omits
# /etc/alpine-release so isolated-vm would load the glibc prebuild and crash.
# Copy the musl prebuild into the path node-gyp-build checks first.
RUN npm ci --omit=dev --ignore-scripts \
	&& node -e 'const fs=require("fs"),os=require("os"),path=require("path"); const dir="/opt/n8n-nodes-seed/node_modules/isolated-vm"; const src=path.join(dir,"prebuilds","linux-"+os.arch(),"isolated-vm.abi"+process.versions.modules+".musl.node"); const dest=path.join(dir,"build","Release"); fs.mkdirSync(dest,{recursive:true}); fs.copyFileSync(src,path.join(dest,"isolated_vm.node"));' \
	&& node /opt/syndicator/patch-ffmpeg-timeout.js /opt/n8n-nodes-seed \
	&& chown -R node:node /opt/n8n-nodes-seed

COPY entrypoint.sh /entrypoint-syndicator.sh
COPY reconcile.js /opt/syndicator/reconcile.js
COPY hash-owner-password.js /opt/syndicator/hash-owner-password.js
COPY workflows /opt/syndicator/workflows
COPY credentials /opt/syndicator/credentials
COPY fonts /opt/syndicator/fonts
RUN chmod +x /entrypoint-syndicator.sh \
	&& chown -R node:node /opt/syndicator

USER node
WORKDIR /home/node

ENTRYPOINT ["tini", "--", "/entrypoint-syndicator.sh"]
