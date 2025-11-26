.devcontainer/devcontainer.json:
{
  "name": "Android Development Codespace",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "settings": {
    "terminal.integrated.shell.linux": "/bin/bash"
  },
  "postCreateCommand": "yes | sdkmanager --licenses",
  "customizations": {
    "vscode": {
      "extensions": [
        "github.copilot",
        "ms-python.python",
        "vscjava.vscode-java-pack"
      ]
    }
  }
}


.Dockerfile:
FROM ubuntu:22.04

# Install essentials
RUN apt-get update && apt-get install -y \
    openjdk-17-jdk \
    unzip \
    wget \
    git \
    curl \
    bash \
    build-essential

# Set JAVA_HOME
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH=$JAVA_HOME/bin:$PATH

# Install Android SDK
RUN mkdir -p /usr/local/android-sdk
ENV ANDROID_SDK_ROOT=/usr/local/android-sdk

RUN wget https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip -O cmd-tools.zip \
    && unzip cmd-tools.zip -d /usr/local/android-sdk/cmdline-tools \
    && rm cmd-tools.zip \
    && mkdir -p /usr/local/android-sdk/cmdline-tools/latest

RUN mv /usr/local/android-sdk/cmdline-tools/cmdline-tools/* /usr/local/android-sdk/cmdline-tools/latest

ENV PATH="$PATH:/usr/local/android-sdk/cmdline-tools/latest/bin:/usr/local/android-sdk/platform-tools:/usr/local/android-sdk/emulator"

# Install SDK packages
RUN yes | sdkmanager --sdk_root=$ANDROID_SDK_ROOT \
    "platform-tools" \
    "platforms;android-34" \
    "build-tools;34.0.0"

# Install Gradle
RUN wget https://services.gradle.org/distributions/gradle-8.5-bin.zip -O gradle.zip \
    && unzip gradle.zip -d /opt/gradle \
    && rm gradle.zip

ENV GRADLE_HOME=/opt/gradle/gradle-8.5
ENV PATH="$PATH:$GRADLE_HOME/bin"

WORKDIR /workspace
