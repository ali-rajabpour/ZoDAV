FROM python:3.15.3-alpine@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b

COPY zodav_audit.py /app/zodav_audit.py
# apk upgrade pulls Alpine security fixes that land before the next Python
# image. The script uses only the standard library, so pip (which vendors an
# outdated setuptools) is removed.
RUN apk upgrade --no-cache \
 && python -m pip uninstall -y pip \
 && mkdir /reports && chown nobody:nobody /reports

# hadolint ignore=DL3066 # nobody is defined in the alpine base image
USER nobody
ENTRYPOINT ["python", "/app/zodav_audit.py"]
CMD ["watch", "/data/zotero", "--reports", "/reports", "--backup-state", "/backup-state"]
