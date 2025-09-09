# dockerfile for a simple Flask API
FROM python:3.8-bullseye
LABEL maintainer="Omar BANOUN"
COPY requirements.txt student_age.py /
RUN apt update -y && apt install -y python3-dev libsasl2-dev libldap2-dev libssl-dev -y
RUN pip3 install -r /requirements.txt
volume ["/data"]
EXPOSE 5000
CMD ["python3", "/student_age.py"]