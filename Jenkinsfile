# Dockerfile to build the mspdotnetapp container

FROM docker.io/library/amazonlinux:latest AS installer

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf
ENV BIN_DIR="/usr/local/bin"
ENV KUBECTL_VERSION="1.26.1"
ENV HELM_VERSION="v3.11.1"
ENV ARGO_Version="v2.0.3"
ENV TARGETOS="linux"
ENV TARGETARCH="amd64"
ENV KUSTOMIZE_VERSION="5.0.0"

# Install required packages and .NET SDKs
RUN yum update -y \
  && yum install -y unzip zip gzip wget openssl tar jq ca-certificates which libicu git \
  && rpm --import https://packages.microsoft.com/keys/microsoft.asc \
  && wget -O /etc/yum.repos.d/microsoft-prod.repo https://packages.microsoft.com/config/fedora/37/prod.repo \
  && dnf install -y dotnet-sdk-8.0 dotnet-sdk-10.0 \
  # Install AWS CLI
  && curl -fSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip \
  && unzip -o -q awscliv2.zip \
  && ./aws/install --bin-dir /aws-cli-bin \
  && rm -rf aws awscliv2.zip \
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

# Configure .NET installation path
RUN DOTNET_INSTALL_DIR="$(dirname "$(readlink -f "$(command -v dotnet)")")" \
  && ln -sfn "${DOTNET_INSTALL_DIR}" /usr/local/dotnet

ENV DOTNET_ROOT="/usr/local/dotnet"
ENV DOTNET_ROOT_X64="/usr/local/dotnet"

# Install SonarScanner
ARG SONAR_SCANNER_VERSION=11.3.0

RUN dotnet tool install dotnet-sonarscanner \
  --tool-path /opt/sonar-scanner \
  --version ${SONAR_SCANNER_VERSION} \
  && chmod -R a+rX /opt/sonar-scanner

# Final Docker image
FROM docker.io/library/amazonlinux:latest

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf

COPY --from=installer /usr/ /usr/
COPY --from=installer /aws-cli-bin/ /usr/local/bin/
COPY --from=installer /opt/sonar-scanner/ /opt/sonar-scanner/

# Install Java 17 and additional packages
RUN yum update -y \
  && yum install -y less groff java-17-amazon-corretto-devel \
  && yum clean all

# Configure Java
RUN JAVA_INSTALL_DIR="$(dirname "$(dirname "$(readlink -f "$(command -v java)")")")" \
  && mkdir -p /opt/java \
  && ln -sfn "${JAVA_INSTALL_DIR}" /opt/java/openjdk

ENV JAVA_HOME="/opt/java/openjdk"
ENV DOTNET_ROOT="/usr/local/dotnet"
ENV DOTNET_ROOT_X64="/usr/local/dotnet"
ENV PATH="${JAVA_HOME}/bin:/opt/sonar-scanner:${DOTNET_ROOT}:${PATH}:/home/jenkins/agent/.dotnet/tools"

# Register .NET runtime
RUN mkdir -p /etc/dotnet \
  && echo "${DOTNET_ROOT}" > /etc/dotnet/install_location \
  && echo "${DOTNET_ROOT}" > /etc/dotnet/install_location_x64

# Basic validation
RUN dotnet --list-sdks \
  && dotnet --list-runtimes \
  && java -version \
  && test -x /opt/sonar-scanner/dotnet-sonarscanner

ENTRYPOINT ["/bin/sh"]
