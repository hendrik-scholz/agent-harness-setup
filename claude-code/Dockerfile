FROM alpine:3.24.4

RUN apk add --no-cache bash curl nodejs npm && \
    npm install -g @anthropic-ai/claude-code@2.1.347 && \
    npm cache clean --force

RUN adduser -h /home/claude -D claude
RUN addgroup claude claude

# additional tools
RUN apk add --no-cache git
RUN apk add --no-cache sox
# Uncomment the following line to install additional tools for the BMad Method https://www.bmadcode.com/method.
# RUN apk add --no-cache bash python3 uv

# additional files
# none

USER claude

# Uncomment the following lines to install additional tools for OpenSpec https://openspec.dev/.
# RUN curl -fsSL https://openspec.dev/cli/install.sh | sh
# ENV PATH="/home/claude/.local/bin:$PATH"

WORKDIR /home/claude

CMD ["/bin/sh"]