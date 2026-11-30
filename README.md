&& dnf install -y dotnet-sdk-8.0 \
&& dnf install -y dotnet-sdk-10.0 \

FROM docker.io/library/amazonlinux:2023 AS installer

