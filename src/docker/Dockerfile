FROM ubuntu:noble-20261120.1
# Always use the most specific tag possible

# Architecture from build system (used for binary downloads)
ARG DOCKER_PLATFORM_CPU_ARCHITECTURE

# Key tools apt can't provide
ENV KUBECTL_VERSION=1.33.13
ENV YQ4_VERSION=4.54.3
ENV AGE_VERSION=1.4.0
ENV JV_VERSION=6.0.3

# Strong checksums to match the above (per architecture)
ENV KUBECTL_SHA512_amd64=891a880438a75dba37fe5f863b63c0ca807576c24d99569df88a631aea4a5eb9c34b93ee7d0f89dc44f2f24fc3087bc0dafca59f66a30ee3a4b51d8721266525
ENV KUBECTL_SHA512_arm64=b3eee04e395fa01e5fad1d4c11aa38de7d42d1870fac7d398b778b1712cf3aa9d781a8a1ff6bd77c6d4a08b1ee858da2999fb692c6fc1d0b58f7f035748a417e
ENV YQ4_SHA512_amd64=878ae8d298d3e1159b9272a093618f4aee78fa118b2d4c2947c90e54f80defda9914e7a42ce5465af523d704b15aeaef9b36b88347bc65d21c13ad6339bf54b7
ENV YQ4_SHA512_arm64=a5d57aeccf68f5c53e55b2522aefd65cb88567e3f0d5670150f98a34bb76b1bb0fc9fb71cef025d1ecab2d9b155ac318154a73eb82a7b62bbe98f839fd940894
ENV AGE_SHA512_amd64=89442f9caa9ee1f651680b07f27a87c88e73292e9c0e87ea43c170e4568b97eab336fd61caabd0371233e672861c844721fdd2730d49a555d5aad4b2739f23f4
ENV AGE_SHA512_arm64=9dbe2db09cfecf1b517ba54e3a12dbf90d5ddb562599aee0ed4b1355acea861f533aeaa2478d6ba998d6174385154aa78da5801e985a73d3929fdffaf9f764e5
ENV JV_SHA512_amd64=c2ca33588b399b14fc24d28c80c19dadfff1ec85c4289c598e1ecc5506fa474474b04dacf8befe138307e081e037c676e46bae79aae977a0320d797ec9c7cd0e
ENV JV_SHA512_arm64=8bc82ddf96661b73e6da4bfc77933beae13808a312011c6afc38ee9ce2293269bb03a08f5d28b4d0dcf064f769e11e68bb95577bf5374cde44ee38694654431f

# Leave a trail of breadcrumbs
LABEL base.project.name="${ProjectName}"
LABEL base.version="${Version}"
LABEL base.docker.tag="${DockerTag}"
LABEL base.docker.image.name="${DockerImageName}"

# Install necessary tools and update packages
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update
RUN apt-get dist-upgrade -y
RUN apt-get install \
    ca-certificates \
    curl \
    debianutils \
    dnsutils \
    iputils-ping \
    netcat-openbsd \
    openssl \
    procps \
    time \
    tzdata \
    -y --no-install-recommends
RUN apt-get clean
RUN rm -rf /var/lib/apt/lists/*

# Install kubectl
RUN curl -sLo /usr/local/bin/kubectl "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${DOCKER_PLATFORM_CPU_ARCHITECTURE}/kubectl"
RUN sha512sum /usr/local/bin/kubectl
RUN eval CHECKSUM=\$KUBECTL_SHA512_${DOCKER_PLATFORM_CPU_ARCHITECTURE} && \
    echo "${CHECKSUM}  /usr/local/bin/kubectl" | sha512sum -c -
RUN chmod +x /usr/local/bin/kubectl

# Install yq 4
RUN curl -sLo /usr/local/bin/yq "https://github.com/mikefarah/yq/releases/download/v${YQ4_VERSION}/yq_linux_${DOCKER_PLATFORM_CPU_ARCHITECTURE}"
RUN sha512sum /usr/local/bin/yq
RUN eval CHECKSUM=\$YQ4_SHA512_${DOCKER_PLATFORM_CPU_ARCHITECTURE} && \
    echo "${CHECKSUM}  /usr/local/bin/yq" | sha512sum -c -
RUN chmod +x /usr/local/bin/yq

# Install age (pinned version, not from distro repos)
RUN curl -sLo /tmp/age.tar.gz "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/age-v${AGE_VERSION}-linux-${DOCKER_PLATFORM_CPU_ARCHITECTURE}.tar.gz"
RUN sha512sum /tmp/age.tar.gz
RUN eval CHECKSUM=\$AGE_SHA512_${DOCKER_PLATFORM_CPU_ARCHITECTURE} && \
    echo "${CHECKSUM}  /tmp/age.tar.gz" | sha512sum -c -
RUN tar xzf /tmp/age.tar.gz -C /usr/local/bin --strip-components=1 age/age age/age-keygen
RUN rm /tmp/age.tar.gz

# Install jv (JSON schema validator)
RUN curl -sLo /tmp/jv.tar.gz "https://github.com/santhosh-tekuri/jsonschema/releases/download/v${JV_VERSION}/jv-v${JV_VERSION}-linux-${DOCKER_PLATFORM_CPU_ARCHITECTURE}.tar.gz"
RUN sha512sum /tmp/jv.tar.gz
RUN eval CHECKSUM=\$JV_SHA512_${DOCKER_PLATFORM_CPU_ARCHITECTURE} && \
    echo "${CHECKSUM}  /tmp/jv.tar.gz" | sha512sum -c -
RUN tar xzf /tmp/jv.tar.gz -C /usr/local/bin jv
RUN rm /tmp/jv.tar.gz

# Create deployment user
ENV KAPTAIN_USER_ID=4242
RUN mkdir -p /home/kaptain
RUN groupadd -g ${KAPTAIN_USER_ID} kaptain
RUN useradd -u ${KAPTAIN_USER_ID} -g kaptain -d /home/kaptain -s /bin/bash kaptain
RUN chown kaptain:kaptain /home/kaptain

# Create directory structure for deployment needs
RUN mkdir -p /kd/bin                       # Deployment scripts
RUN mkdir -p /kd/manifests                 # Env declaration manifests
RUN mkdir -p /kd/cluster-scoped-on-behalf  # Delegated cluster-scoped resources (dual use)
RUN mkdir -p /kd/secrets                   # Encrypted secret values
RUN mkdir -p /kd/work                      # Working dir for processing, logging, etc
# cluster-scoped-on-behalf dual use: env images hold their own delegated set
# flat (reference only, ignored by the env deploy); rp images hold one run-*
# subdir per delegating child, each applied on that child's behalf.

# Put the deploy scripts on the path so we can run them naturally
ENV PATH="/kd/bin:${PATH}"

# Where the notify plugins find their config, secrets and per-run state
ENV NOTIFY_WORK_BASE="/kd/work"
ENV NOTIFY_CONFIG_BASE="/configmap"
ENV NOTIFY_SECRETS_BASE="/secret"

# Set timezone to UTC and locale to UTF-8 C, so times, sort order and character
# handling don't depend on the base distro.
ENV TZ="UTC"
ENV LC_ALL="C.UTF-8"

# Make the working dir writeable and set it as the workdir
RUN chown kaptain:kaptain /kd/work
WORKDIR /kd/work

ENV ENVIRONMENT="NOT_SET"
ENV PS1="\u@\h:\w \${ENVIRONMENT}\\$ "

# No entry point or command since end use can take multiple forms
