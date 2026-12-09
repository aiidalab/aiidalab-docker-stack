ARG BASE
FROM ${BASE}

LABEL maintainer="AiiDAlab Team <aiidalab@materialscloud.org>"

USER root

# build-essential: includes GCC compilers that are needed when building
# pip packages from sources, which often seems to happen for pymatgen:
# https://pymatgen.org/installation.html#installation-tips-for-optional-libraries
# rsync: needed to support the new AiiDA backup command
# povray: rendering engine used in aiidalab-widgets-base
# bc: needed to compute the resources for computer setup
ENV EXTRA_APT_PACKAGES="curl povray rsync build-essential bc"

# For ARM64 we also install a few more packages for compiling from source,
# which is more often needed on ARM64.
# Update ca-certificates package to mitigate https://emudhra.we-have-a-problem.com/
ARG TARGETARCH
RUN if [ "$TARGETARCH" = "arm64" ]; then \
        EXTRA_APT_PACKAGES="libhdf5-serial-dev pkg-config ${EXTRA_APT_PACKAGES}"; \
    fi;\
    apt-get update --yes && \
    apt-get install --yes --no-install-recommends ca-certificates ${EXTRA_APT_PACKAGES} && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/

ARG AIIDA_VERSION

# Pin certain shared requirements in the base environment
# so that user cannot change their version and accidently break themselves.
# Pin aiida-core to the exact installed version
# to prevent accidental upgrade or downgrade that might
# induce DB migration or break shared dependencies of AiiDAlab Apps.
RUN echo "aiida-core==${AIIDA_VERSION}" > /opt/requirements.txt

# Pin jupyter-notebook to prevent downgrades or upgrades to v7
RUN echo "notebook==$(jupyter-notebook --version)" >> /opt/requirements.txt

RUN cat /opt/requirements.txt | xargs -I{} conda config --system --add pinned_packages {}

# Configure pip to use the same requirements file as constraints file.
ENV PIP_CONSTRAINT=/opt/requirements.txt
# Ensure that pip installs packages to '~/.local/lib/python3.X/site-packages/' by default
# by implicitly passing the '--user' option to 'pip install'
# Otherwise, pip would install into /opt/conda and such packages would be lost
# when the container exits.
# NOTE: We specifically chose the location '/opt/conda/pip.conf'
# which represents the 'site' config file when VIRTUAL_ENV is not set, per:
# https://pip.pypa.io/en/stable/topics/configuration/#configuration-files
# Other locations such as '~/.config/pip/pip.conf' or '/etc/pip.conf' would interfere with virtual environments,
# for example those used by pre-commit.
# We can't use the PIP_USER env variable for the same reason.
# To better understand this, try running `pip config debug` and see
# https://github.com/aiidalab/aiidalab-docker-stack/issues/501
COPY pip.conf "${CONDA_DIR}/pip.conf"

# Upgrade pip to latest
# Update certificates to make sure we're not vulnerable to
# https://emudhra.we-have-a-problem.com/
# Install aiida-core and other shared requirements.
# NOTE: `asyncssh<=2.24.0` has wrong metadata on conda-forge with outdated "cryptography" minimum version, see:
# https://github.com/conda-forge/asyncssh-feedstock/pull/75
# Even though the issue has been fixed, for some reason mamba resolver is still picking up
# the old asyncssh version unless we specify the minimum version here explicitly.
RUN mamba update -y pip "certifi>=2026.10.23" "ca-certificates>=2026.10.23" && \
     mamba install --yes "asyncssh>=2.24.1" aiida-core.atomic_tools==${AIIDA_VERSION} mamba-bash-completion && \
     pip check && \
     mamba clean --all -f -y && \
     fix-permissions "${CONDA_DIR}"

# Enable verdi autocompletion.
RUN mkdir -p "${CONDA_DIR}/etc/conda/activate.d" && \
     echo 'eval "$(_VERDI_COMPLETE=bash_source verdi)"' >> "${CONDA_DIR}/etc/conda/activate.d/activate_aiida_autocompletion.sh" && \
     chmod +x "${CONDA_DIR}/etc/conda/activate.d/activate_aiida_autocompletion.sh" && \
     fix-permissions "${CONDA_DIR}"

# Configure AiiDA profile.
COPY config-quick-setup.yaml .
COPY before-notebook.d/* /usr/local/bin/before-notebook.d/

# Configure AiiDA.
ENV SETUP_DEFAULT_AIIDA_PROFILE=true
ENV AIIDA_PROFILE_NAME=default
ENV AIIDA_USER_EMAIL=aiida@localhost
ENV AIIDA_USER_FIRST_NAME=Giuseppe
ENV AIIDA_USER_LAST_NAME=Verdi
ENV AIIDA_USER_INSTITUTION=Khedivial

# Install the load-singlesshagent.sh script as described here:
# https://aiida.readthedocs.io/projects/aiida-core/en/v2.0.0/howto/ssh.html#starting-the-ssh-agent
# The startup of this script is configured in the before-notebook.d/20_setup-ssh.sh file.
COPY load-singlesshagent.sh /opt/bin/

# Add ~/.local/bin to PATH where the dependencies get installed via pip
ENV PATH=${PATH}:/home/${NB_USER}/.local/bin

# User-created conda environments go to ~/.conda/envs/ (persists across
# container restarts via volume mount). Build-time environments like
# aiida-core-services stay in /opt/conda/envs/ (updated with the image).
RUN conda config --system --add envs_dirs "~/.conda/envs"
RUN mkdir -p "/home/${NB_USER}/.conda/envs" && fix-permissions "/home/${NB_USER}/.conda"

USER ${NB_USER}

WORKDIR "/home/${NB_USER}"
