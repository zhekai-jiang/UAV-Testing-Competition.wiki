Welcome to the UAV-Testing-Competition wiki!

`cd` into `snippets`

Build:

```
docker build --tag 'uav' .
```

Run:
```
docker run -it --name uav uav
```

If you want everything synced with the local computer:
```
docker run -it --name uav -v <root directory in your local machine>/snippets:/src/generator uav
```

To detach (but not stop) the container: Control-p then Control-q

To reattach
```
docker attach uav
```

To execute

```
python3 mhs_generator.py
```

or

```
python3 cli.py generate case_studies/mission1.yaml 2
```

or (only if the test case is already defined in a yaml file)

```
aerialist exec --test case_studies/mission1.yaml
```