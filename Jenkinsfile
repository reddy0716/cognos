# Dockerfile to build the mspdotnetapp container
# Supports .NET 8, .NET 10, Java 17 and SonarScanner 11.3.0

FROM docker.io/library/amazonlinux:latest AS installer

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf

ENV BIN_DIR="/usr/local/bin"
ENV KUBECTL_VERSION="1.26.1"
ENV HELM_VERSION="v3.11.1"
ENV ARGO_Version="v2.0.3"
ENV TARGETOS="linux"
ENV TARGETARCH="amd64"
ENV KUSTOMIZE_VERSION="5.0.0"

# Install required packages and .NET 8 & .NET 10
RUN yum update -y \
  && yum install -y unzip \
  && yum install -y zip \
  && yum install -y gzip \
  && yum install -y wget \
  && yum install -y openssl \
  && yum install -y tar \
  && yum install -y jq \
  && yum install -y ca-certificates \
  && yum install -y which \
  && yum install -y libicu \
  && rpm --import https://packages.microsoft.com/keys/microsoft.asc \
  && wget -O /etc/yum.repos.d/microsoft-prod.repo https://packages.microsoft.com/config/fedora/37/prod.repo \
  && dnf install -y dotnet-sdk-8.0 dotnet-sdk-10.0 \
  # Install AWS CLI
  && curl -fSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip \
  && unzip -o -q awscliv2.zip \
  && ./aws/install --bin-dir /usr/local/bin \
  && rm -rf aws awscliv2.zip \
  # Install Git
  && yum install -y git \
  # Install kubectl
  && wget https://storage.googleapis.com/kubernetes-release/release/v${KUBECTL_VERSION}/bin/linux/amd64/kubectl \
  && chmod +x kubectl \
  && mv kubectl ${BIN_DIR} \
  # Install Kustomize
  && curl -fL https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v${KUSTOMIZE_VERSION}/kustomize_v${KUSTOMIZE_VERSION}_${TARGETOS}_${TARGETARCH}.tar.gz | tar xz \
  && chmod +x kustomize \
  && mv kustomize ${BIN_DIR} \
  # Install Helm
  && curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 \
  && chmod 700 get_helm.sh \
  && ./get_helm.sh \
  && rm -f get_helm.sh \
  && yum clean all

# Verify both .NET SDK installations
RUN dotnet --info \
  && dotnet --list-sdks \
  && dotnet --list-runtimes \
  && dotnet --list-sdks | grep -E '^8\.0\.' \
  && dotnet --list-sdks | grep -E '^10\.0\.'

# Configure stable .NET installation path
RUN DOTNET_INSTALL_DIR="$(dirname "$(readlink -f "$(command -v dotnet)")")" \
  && echo "Detected .NET installation: ${DOTNET_INSTALL_DIR}" \
  && test -d "${DOTNET_INSTALL_DIR}/host/fxr" \
  && ln -sfn "${DOTNET_INSTALL_DIR}" /usr/local/dotnet

# ==================================================
# Final Docker image
# ==================================================

FROM installer AS final

# Install Java 17 and additional packages
RUN yum update -y \
  && yum install -y less groff \
  && yum install -y java-17-amazon-corretto-devel \
  && yum clean all

# ==================================================
# Java Runtime Configuration
# ==================================================

RUN JAVA_INSTALL_DIR="$(dirname "$(dirname "$(readlink -f "$(command -v java)")")")" \
  && echo "Detected Java installation: ${JAVA_INSTALL_DIR}" \
  && test -x "${JAVA_INSTALL_DIR}/bin/java" \
  && mkdir -p /opt/java \
  && ln -sfn "${JAVA_INSTALL_DIR}" /opt/java/openjdk

ENV JAVA_HOME="/opt/java/openjdk"
ENV PATH="${JAVA_HOME}/bin:${PATH}"

# ==================================================
# .NET Runtime Configuration
# ==================================================

ENV DOTNET_ROOT="/usr/local/dotnet"
ENV DOTNET_ROOT_X64="/usr/local/dotnet"
ENV PATH="${PATH}:${DOTNET_ROOT}:/home/jenkins/agent/.dotnet/tools"

# Register the .NET runtime installation
RUN mkdir -p /etc/dotnet \
  && echo "${DOTNET_ROOT}" > /etc/dotnet/install_location \
  && echo "${DOTNET_ROOT}" > /etc/dotnet/install_location_x64

# ==================================================
# Install SonarScanner for .NET
# ==================================================

ARG SONAR_SCANNER_VERSION=11.3.0

RUN dotnet tool install dotnet-sonarscanner \
  --tool-path /opt/sonar-scanner \
  --version ${SONAR_SCANNER_VERSION} \
  && chmod -R a+rX /opt/sonar-scanner

# Add SonarScanner to PATH
ENV PATH="/opt/sonar-scanner:${PATH}"

# ==================================================
# Verify both .NET SDKs, runtimes and Java
# ==================================================

RUN echo "DOTNET_ROOT=${DOTNET_ROOT}" \
  && echo "DOTNET_ROOT_X64=${DOTNET_ROOT_X64}" \
  && echo "JAVA_HOME=${JAVA_HOME}" \
  && test -d "${DOTNET_ROOT}/host/fxr" \
  && test -x "${JAVA_HOME}/bin/java" \
  && dotnet --version \
  && dotnet --info \
  && dotnet --list-sdks \
  && dotnet --list-runtimes \
  && dotnet --list-sdks | grep -E '^8\.0\.' \
  && dotnet --list-sdks | grep -E '^10\.0\.' \
  && dotnet --list-runtimes | grep -E '^Microsoft\.NETCore\.App 8\.0\.' \
  && dotnet --list-runtimes | grep -E '^Microsoft\.NETCore\.App 10\.0\.' \
  && dotnet --list-runtimes | grep -E '^Microsoft\.AspNetCore\.App 8\.0\.' \
  && dotnet --list-runtimes | grep -E '^Microsoft\.AspNetCore\.App 10\.0\.' \
  && java -version \
  && javac -version

# Verify SonarScanner installation
RUN dotnet tool list --tool-path /opt/sonar-scanner \
  && test -x /opt/sonar-scanner/dotnet-sonarscanner

# Verify additional tools
RUN aws --version \
  && git --version \
  && kubectl version --client \
  && helm version --short \
  && kustomize version

ENTRYPOINT ["/bin/sh"]
