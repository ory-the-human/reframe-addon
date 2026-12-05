# Built on the device from reframe's code at REFRAME_REF, on the last release's image
# (Python, adb, ffmpeg). Raise the base with each release whose dependencies change.
FROM ghcr.io/ory-the-human/reframe:0.2.0
ARG REFRAME_REF=addon-mode
COPY --from=mwader/static-ffmpeg:7.1@sha256:a8090df5f5608daef387e1b2e93b98aaacb4d92153ad904e7d715c725724fca4 /ffprobe /usr/local/bin/
ADD https://github.com/ory-the-human/reframe/archive/${REFRAME_REF}.tar.gz /tmp/reframe.tar.gz
RUN pip install --no-cache-dir --no-deps --force-reinstall /tmp/reframe.tar.gz
