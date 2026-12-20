FROM python:3.15.3-alpine@sha256:ea999940db7b53a00bca06859e4f9e029f432f6c9a30a5138ef3a6e74925d568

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
