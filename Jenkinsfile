# Dockerfile to build the mspdotnetapp container

FROM docker.io/library/amazonlinux:latest AS installer

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf

ENV BIN_DIR "/usr/local/bin"
ENV KUBECTL_VERSION "1.26.1"
ENV HELM_VERSION "v3.11.1"
ENV ARGO_Version "v2.0.3"
ENV TARGETOS "linux"
ENV TARGETARCH "amd64"
ENV KUSTOMIZE_VERSION "5.0.0"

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
  && curl https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip \
  && unzip -o -q awscliv2.zip \
  && ./aws/install --bin-dir /aws-cli-bin \
  # Install Git
  && yum install -y git \
  && git init \
  # Install kubectl
  && wget https://storage.googleapis.com/kubernetes-release/release/v1.26.1/bin/linux/amd64/kubectl \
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
  && yum install -y java-17-amazon-corretto-devel

# Verify the installation
RUN java -version

# Define SonarScanner version
ARG SONAR_SCANNER_VERSION=6.2.0.85879

# Download and install SonarScanner for .NET
RUN curl -LO https://github.com/SonarSource/sonar-scanner-msbuild/releases/download/6.2.0.85879/sonar-scanner-6.2.0.85879-net-framework.zip \
    && mkdir -p /opt/sonar-scanner \
    && unzip sonar-scanner-6.2.0.85879-net-framework.zip -d /opt/sonar-scanner \
    && rm sonar-scanner-6.2.0.85879-net-framework.zip \
    && ln -s /opt/sonar-scanner/sonar-scanner-6.2.0.85879-net-framework /opt/sonar-scanner/latest

# Add SonarScanner to PATH
ENV PATH="/opt/sonar-scanner/latest:${PATH}"

RUN unset http_proxy
RUN unset https_proxy

# Final Docker image
FROM docker.io/library/amazonlinux:latest

RUN echo "proxy=http://10.151.204.100:8080" >> /etc/yum.conf

COPY --from=installer /usr/ /usr/
COPY --from=installer /aws-cli-bin/ /usr/local/bin/

RUN yum update -y \
  && yum install -y less groff \
  && yum clean all

# .NET runtime configuration
ENV DOTNET_ROOT=/usr/lib64/dotnet
ENV DOTNET_ROOT_X64=/usr/lib64/dotnet

RUN unset http_proxy
RUN unset https_proxy

ENTRYPOINT ["/bin/sh"]
