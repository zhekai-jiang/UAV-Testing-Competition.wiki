Welcome to the UAV-Testing-Competition wiki!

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
docker run -it --name uav -v /Users/jiangzhekai/projects/UAV-Testing-Competition/snippets:/src/generator uav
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

Or

```
aerialist exec --test case_studies/mission1.yaml
```

Or

```
python3 cli.py generate case_studies/mission1.yaml 2
```
