---
name: riftland-blender-to-tour
description: "Turn an interior or architecture scene open in Blender (through a Blender MCP) into a photoreal real-estate walkthrough film: one camera per room, a GLB export, the upload from Blender, the project, the units question, the storyboard and the film. Use when: \"tengo el depto modelado en Blender, haceme el recorrido\", \"exportá la escena de Blender y filmala\", \"del modelo 3D a un video inmobiliario\", \"Blender to walkthrough video\", \"film my Blender interior\". NOT for: a product turntable or orbit (use product-spin); making a 3D model from photos (use 3d-model)."
version: 1.0.0
---

# Blender to a walkthrough film

Pairs a Blender MCP (the scene open in the user's Blender) with Riftland: you place one camera per room in Blender, export the scene as a GLB, upload it from Blender's own Python and Riftland turns each camera into a room of a 3D model project. From there it is the floor-plan film: a photoreal photo per room, a storyboard rendered as animatics from the model, the film shot by shot, labeled.

## Ask only if missing
Which rooms to film (default: every room), the frame (16:9 or 9:16) and, when the scene doesn't say it, the units the model was built in. Infer the rest.

## 1. Cameras in Blender (one per room)
Look at the scene first (in blender-mcp, `get_scene_info`; run Python with `execute_blender_code`: other Blender MCPs name their tools differently). Then, in one Python call:
- Name each camera after its room, in Spanish or English ("Living", "Cocina", "Dormitorio 1", "Baño"): Riftland types each room by its camera's name and asks only about the unclear ones.
- Never put a camera in a stair, elevator, shaft or void: they are never rendered.
- Eye height about 1.5 m, in a corner or the doorway, looking across the room; a wide lens (18–24 mm). At most 48 cameras.

```python
import bpy, json, os, tempfile, urllib.request
from mathutils import Vector

CAMERAS = {  # room name: (eye position, point it looks at), meters, Blender axes (Z up)
    "Living": ((0.6, 0.6, 1.5), (4.0, 3.5, 1.2)),
    "Cocina": ((5.2, 0.5, 1.5), (7.5, 2.5, 1.0)),
}
scene = bpy.context.scene
scene.render.resolution_x, scene.render.resolution_y = 1920, 1080  # 16:9 (1080 × 1920 for 9:16)
for name, (eye, look) in CAMERAS.items():
    cam = bpy.data.objects.new(name, bpy.data.cameras.new(name))
    cam.data.lens = 20
    scene.collection.objects.link(cam)
    cam.location = eye
    cam.rotation_euler = (Vector(look) - Vector(eye)).to_track_quat("-Z", "Y").to_euler()
path = os.path.join(tempfile.gettempdir(), "Recorrido.glb")
bpy.ops.export_scene.gltf(filepath=path, export_format="GLB", export_cameras=True, export_apply=True, export_yup=True)
print(path, os.path.getsize(path))
```

- `export_cameras=True` writes the cameras (off by default), `export_apply=True` applies the modifiers, `export_yup=True` (the default) turns Blender's Z up into glTF's Y up. Blender units are meters unless the scene's unit scale says otherwise: tell Riftland what they are in step 3.
- Keep it under 120 MB: no Draco compression, no hidden high-poly props. Remove cameras that aren't rooms before exporting (render cameras, turntables).

## 2. Upload the GLB from Blender
1. `media_upload` with `filename` "Recorrido.glb" and `mime_type` "model/gltf-binary": it returns a one-time `upload_url` (PUT, 30 minutes).
2. Do the PUT from Blender's Python (the file is on the user's machine, where Blender runs), in a second call:

```python
UPLOAD_URL = "the upload_url of media_upload"
with open(path, "rb") as f:
    req = urllib.request.Request(UPLOAD_URL, data=f.read(), method="PUT", headers={"Content-Type": "model/gltf-binary"})
with urllib.request.urlopen(req, timeout=600) as r:
    print(json.loads(r.read())["asset_id"])
```

3. The answer carries the `asset_id` (the `upload_id` works too). The PUT fails (no network in Blender, link expired): call `media_upload` again and run its `curl` from a shell on the same file, or `media_upload_widget` so the user drops it in the chat.

## 3. The project
- One apartment or house: `plan_interpret` with `media` = the asset id (a .glb is detected; `model` true says it explicitly). There is nothing to read: Riftland makes one synthetic room per camera (provisional, 1 × 1 m) and returns the project.
- A development with several units, a brochure or renders: `property_create` with every file in `media`, then `property_update` `units` add {name, from: the GLB's kit id} (its role must be model) to create the unit's model project. Its questions come with the property's (`property_get`) and are answered with `property_update` `answers` ("plan:<plan_id>:scale" and so on).
- The units question comes first: "El modelo mide 12,4 × 8,1 × 2,7 m. ¿Es correcto?". Ask the user with the real size; answer with `plan_update` `ops` [{op: "answer", item: "scale", value}]: yes (as is), *1 (meters), /100 (centimeters), /1000 (millimeters), *0.0254 (inches). `set_model_units` with a `factor` sets any other.
- A camera whose name says nothing gets a question ("¿Qué ambiente muestra la cámara 3?"): ask, then answer with its room type. A missing room: `add_model_camera` (position, target and fov in model units, a type).
- The model has its own ceilings: `set_model_ceiling` on false (Riftland adds a flat ceiling by default). Its materials are kept; `set_model_materials` catalog lets the finishes of `plan_update` `finishes` rule instead.
- Then `plan_update` with `confirm` true (free).

## 4. Photos, storyboard and film
1. Photos first (the film starts from them): `quote` with tool `plan_render_images`, tell the user the credits, run `plan_render_images`, `jobs_wait`, then `plan_get` and show them.
2. Storyboard: `plan_storyboard` with `rules` true gives one shot per camera, or write your own list (step 1 with `plan_id` alone gives the rooms, the moves and the schema; send `shots`). A model project's shots are push or static from each camera. Both cost 1 credit (the animatics): `quote` first.
3. Show the user every animatic (`plan_get`, `storyboard` shots): that is how the camera will move. With their ok: `plan_storyboard` `edit` {approve: true} (free).
4. Agree music and voice-over (you write the script with the user), `quote` with tool `plan_render_film`, get a yes, run `plan_render_film`, `jobs_wait` with every job id (5–15 minutes), then `plan_get` for the film and its SRT.

## Cost (approximate)
Import, questions, confirmation and edits are free. Photos are charged per room (about 20 credits each), the storyboard 1 credit, the film by shot and seconds (about 120 credits per 6 s shot plus the cut). Always `quote`: it is exactly what is charged.

## Check before delivering
- Each room's photo keeps the model's walls, openings and furniture; the fidelity note of each shot says if it drifted (it informs, never rejects).
- Every image and the film carry the legal label: it says they are illustrative, made from the project's 3D model. Keep it on unless the user asks, and warn them if they do.

## Next steps to offer
Variants of the photos (`plan_render_images` `variant`: empty, furnished or another style), the 9:16 cut for social media, `plan_export` glb to bring the furnished blockout of a 2D floor plan into Blender (each room's camera comes with it), the common spaces of a development (`property_render`).

## Riftland essentials (every job)
- Reply in the user's language. Tool errors and job stages come in Spanish: translate them when needed.
- Questions: ask only what you can't infer, at most 4, as labeled options, and skip what the conversation already answers. Default the rest and say your defaults in one line.
- Riftland results: reuse them by id (`ast_…`, or the job id `job_…` / `job_…#2`) in any file field, and look at them with `media_view` (image, video frames, audio waveform). Never download a result to look at it or to upload it again.
- User files: pass public https file URLs as they are. Attached in Claude: `media_upload` (`filename`), then run its `curl` on `/mnt/user-data/uploads/<name>` in your sandbox. With a shell, the same on the local file. No sandbox, no network or a failed PUT: `media_upload_widget` (the user drops the files in the chat and you get the ids in their next message); in clients without MCP Apps, the `browser_upload_url` of `media_upload`.
- Words: for an image or a video you write the prompt and pick the model from the shortlist (`models_explore` `list`), then call `generate_image` / `generate_video` (skill `create`): the prompt reaches the model as you wrote it. In the studios Riftland runs no LLM over MCP either: scripts, ad copy and brand texts come from you, in the tool's fields (`script`, `copy`, `concepts`, `manual`). The user pays only for the media.
- Spending, images and videos (`create`, `generate_image`, `generate_video`): always send a `max_credits` the user agreed to in this conversation; a price above it spends nothing. No `quote` needed.
- Spending, studios and every other paid tool: `quote` with the same tool and arguments before running it, and tell the user the credits. Get a yes above 100 credits unless they already approved that spend. Not enough credits: don't run it; share the buy link and offer a cheaper option.
- Waiting: `jobs_wait` with every job id (`timeout_seconds` up to 55). Call it again while any job is queued or running, with a short progress note every few calls. If you can't keep waiting, share the `appUrl` and resume later with `jobs_get`.
- `awaiting_approval`: show the `preview`, say what to check and how many credits a reject gives back (`refundOnReject`); `job_action` `approve` or `reject` only on the user's word.
- Deliver: the result links (`url`; `downloadUrl` to keep the file; `appUrl` to edit or remix) and one summary line: what was made, the credits charged and the `balance`. No ids, JSON or assembled prompts unless the user asks (keep the ids to reuse results).
- A failed job is refunded automatically: say so. Retry at most once, and only when the error says it is transient; otherwise show the error's own fix.
- Tools: A tool a skill names that is not in your tool list still works when you call it by name. To have every tool listed, call `tools_profile` with `profile` `full` when the user asks for a studio tool directly.
- Other skills are named by id: load them with `skill_get` (`skill_id`), or use them directly if installed as `riftland-<id>`.
