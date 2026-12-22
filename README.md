# ActiveSight

ActiveSight is a collection of computer vision experiments developed for the [Robofox](https://www.youtube.com/@robofoxlab) video series by Ali Agabalazade. The experiments cover 3D reconstruction, active perception, reinforcement learning and practical applications of computer vision.

## Notebooks

| Topic | Notebook | Video |
| --- | --- | --- |
| Camera geometry | [01](notebooks/E01-camera-geometry/01_camera_geometry.ipynb) | [E01](https://www.youtube.com/shorts/GjR9n6ujiD4) |
| Multi-view reconstruction | [02](notebooks/E02-second-look/02_second_look.ipynb) | [E02](https://www.youtube.com/shorts/80HtbaIudt8) |
| Next-best-view selection | [03](notebooks/E03-next-best-view/03_next_best_view.ipynb) | [E03](https://www.youtube.com/shorts/dNO33T4F5qA) |
| 3D box fitting | [04](notebooks/E04-invisible-cut/04_box_fit.ipynb) | [E04](https://www.youtube.com/shorts/cSA9sCZq774) |
| Reinforcement and imitation learning | [05–08](notebooks/E05-learning-to-look/) | [E05](https://www.youtube.com/shorts/wiu60YRmnBg) |
| Virtual sonar | [09](notebooks/Batman-virtual-sonar/09_virtual_sonar.ipynb) | [Batman](https://www.youtube.com/shorts/l9UFbA5EY8I) |
| Invisibility window | [10](notebooks/Invisibility-Window/10_invisibility_window.ipynb) | [Invisibility Window](https://www.youtube.com/shorts/0v8JRmTJskc) |

## Running the notebooks

```sh
python -m pip install jupyterlab ipywidgets numpy matplotlib plotly pillow mujoco torch opencv-contrib-python
jupyter lab
```

Run notebooks 01–04 in order. For the invisibility effect, notebook 10 includes instructions for using your own footage (section 18). The notebooks do not distribute original footage, model weights or the full historical RL benchmark data. Notebook 04 covers the geometry underlying E04 rather than the exact filmed scene.
