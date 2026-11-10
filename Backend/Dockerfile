From python:3.8-slim-buster

ADD requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

ADD . /app
Workdir /app
EntryPoint ["python"]
CMD ["app.py"]