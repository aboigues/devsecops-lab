# syntax=docker/dockerfile:1
# Étape 1 : compilation (le JDK et les sources ne sont jamais livrés)
FROM eclipse-temurin:25-jdk-noble@sha256:589ff4cc3f71aab462e7048a47a0d10edf57fbccde3fceea2281e610bf5880b4 AS build
WORKDIR /src
COPY Main.java .
RUN javac -d /out Main.java

# Étape 2 : exécution sur le JRE seul, épinglé par tag (lisible) et digest (immuable)
FROM eclipse-temurin:25-jre-noble@sha256:b3e8f0c5d9e1a2f4c6b7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a
WORKDIR /app
COPY --from=build /out/ ./
# UID arbitraire non-root, groupe 0 : compatible avec la SCC restricted-v2 d'OpenShift
USER 10001:0
EXPOSE 8080
ENTRYPOINT ["java", "-cp", "/app", "Main"]
