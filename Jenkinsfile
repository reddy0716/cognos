# Dockerfile to build the mspdotnetapp container - .NET 10

FROM docker.io/library/amazonlinux:2023 AS installer

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf

ENV BIN_DIR="/usr/local/bin"
ENV KUBECTL_VERSION="1.26.1"
ENV HELM_VERSION="v3.11.1"
ENV ARGO_Version="v2.0.3"
ENV TARGETOS="linux"
ENV TARGETARCH="amd64"
ENV KUSTOMIZE_VERSION="5.0.0"

# Install required packages and .NET 10 & .NET 8 SDK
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
  && dnf install -y dotnet-sdk-10.0 \
  && curl https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip \
  && unzip -o -q awscliv2.zip \
  && ./aws/install --bin-dir /aws-cli-bin \
  # Install Git
  && yum install -y git \
  && git init \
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
  # Install Java 17
  && yum install -y java-17-amazon-corretto-devel

# Verify Java and .NET installations
RUN java -version \
  && dotnet --info \
  && dotnet --list-sdks \
  && dotnet --list-runtimes

# Create a stable .NET installation path
RUN DOTNET_INSTALL_DIR="$(dirname "$(readlink -f "$(command -v dotnet)")")" \
  && echo "Detected .NET installation: ${DOTNET_INSTALL_DIR}" \
  && test -d "${DOTNET_INSTALL_DIR}/host/fxr" \
  && ln -sfn "${DOTNET_INSTALL_DIR}" /usr/local/dotnet

RUN unset http_proxy
RUN unset https_proxy

# ==================================================
# Final Docker image
# ==================================================

FROM docker.io/library/amazonlinux:2023

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf

COPY --from=installer /usr/ /usr/
COPY --from=installer /aws-cli-bin/ /usr/local/bin/

RUN yum update -y \
  && yum install -y less groff \
  && yum clean all

# ==================================================
# .NET Runtime Configuration - SonarScanner Fix
# ==================================================

ENV DOTNET_ROOT="/usr/local/dotnet"
ENV DOTNET_ROOT_X64="/usr/local/dotnet"
ENV PATH="${PATH}:${DOTNET_ROOT}:/home/jenkins/agent/.dotnet/tools"

# Register the .NET runtime installation
RUN mkdir -p /etc/dotnet \
  && echo "${DOTNET_ROOT}" > /etc/dotnet/install_location \
  && echo "${DOTNET_ROOT}" > /etc/dotnet/install_location_x64

# Verify both .NET SDKs and runtimes in the final image
RUN echo "DOTNET_ROOT=${DOTNET_ROOT}" \
  && echo "DOTNET_ROOT_X64=${DOTNET_ROOT_X64}" \
  && test -d "${DOTNET_ROOT}/host/fxr" \
  && dotnet --version \
  && dotnet --info \
  && dotnet --list-sdks \
  && dotnet --list-runtimes \
  && dotnet --list-sdks | grep -E '^8\.0\.' \
  && dotnet --list-sdks | grep -E '^10\.0\.' \
  && dotnet --list-runtimes | grep -E '^Microsoft\.NETCore\.App 8\.0\.' \
  && dotnet --list-runtimes | grep -E '^Microsoft\.NETCore\.App 10\.0\.' \
  && java -version

RUN unset http_proxy
RUN unset https_proxy

ENTRYPOINT ["/bin/sh"]
