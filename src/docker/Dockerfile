FROM ubuntu:noble-20261120.1
# Always use the most specific tag possible

# Architecture from build system (used for binary downloads)
ARG DOCKER_PLATFORM_CPU_ARCHITECTURE

# Key tools apt can't provide
ENV KUBECTL_VERSION=1.35.11
ENV YQ4_VERSION=4.50.1
ENV AGE_VERSION=1.3.1
ENV JV_VERSION=6.0.3

# Strong checksums to match the above (per architecture)
ENV KUBECTL_SHA512_amd64=0873aa7a3f2600dd87eea0d84e964717b8315dd255201dcafb117a7fc6f9e71fba508aa856d1280ff922afb8737a9f4b25815e048182987e683979b79a91c431
ENV KUBECTL_SHA512_arm64=8e56cf9a6d9e022409b7b1cbddda9d919de3587177e14a51c8ee95efa42351d04c38e979c3588c0555cae4814b5a5d683115490fc962e775b38bc58a682f1d13
ENV YQ4_SHA512_amd64=b1043cf55e440e7bd45c9c74b7bd2cdac76bbe9d6de6aff5eaa41159cc6c20c9225d9f7a80874f124a3e55b5732303e6f6164ed7aa7d32fa0d4077cb261782ce
ENV YQ4_SHA512_arm64=b7b71e9911eb39594aca025f211de2790ba795690b5ac9e26db951f24f1b0bb1358ef7f1b3b6b5bbf4c276e251e906cab6138b621d49803a946f8566ce3c6b01
ENV AGE_SHA512_amd64=425e3f7bcd3bee2ac5e356d45f86b208a15a4ddf0c5fe512047fbe08d77a4b957b3c5db699c49c281bd20f8bc1e76ab93753ab99593ff747742808769dccc070
ENV AGE_SHA512_arm64=7f7920f5f199e46b568bec464e870fd61baae67140ddb5ed104c458ee89cdfbb7c4f48873cfa73c1218dc2a023227e7bacf635480e678a480aeac04e0f330b1f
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
