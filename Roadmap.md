# Up next

- Full screen and windowed at runtime
- Set window to full size of screen, e.g. `width: :screen_width, height: :screen_width`
- Direct draw, add render loop
- Flip images, sprites (using S2D API)
- Media anchor points, e.g. `Image.new('ship.png', anchor: :center)` (use S2D API)
- Remove `build --all`
- Hide/show cursor
- Make sure opacity says same when color is updated (e.g. with color string)
- Don’t update background every frame
- File access check, exists and readable
- [ruby2d.com] Add PowerShell to windows docs
- Simplify setting fps, like `set fps: 30`, add to docs
- Set icon (and in testcard)
- Use S2D version of `SDL_GetBasePath()`
- Use keyword arguments, test with MRuby 2.0
- Add opacity to `new`
- [ruby2d.com] Add `icon: image.png` to docs
- [ruby2d.com] Add iOS and tvOS documentation
- Add image flipping
- Sprite color and opacity methods
- Add minimum MRuby version ([issue](https://github.com/ruby2d/ruby2d/issues/130))
- Sprite, have `play` return self ([Gitter](https://gitter.im/ruby2d/ruby2d?at=5cd3d445b149ca50985d9aac))
- Return self on more objects, e.g. `Music.new('sound.wav').play`
- Setters for Sprite, like `spr.time = `
- Set window properties dynamically, like `fps_cap` for example
- Optionally pass ticks to update, e.g. `update do |ticks|`
- [ruby2d.com] More examples in docs, e.g. `image.rotate = 20`
- Shorthand for setting boolean attributes? e.g. `set :high_dpi` instead of `set high_dpi: true`
- Rename `highdpi` to `high_dpi`
- Enhanced `colorize` with RGB, see @Souravgoswami's implementation
- Screen shake
- Fix formatted string in `S2D_SetText` ([see Gitter](https://gitter.im/ruby2d/ruby2d?at=5c19756df404331419304c00)), example:
  ```
  t = Text.new ""
  
  update do
    t.text = "%s"
  end
  ```
- Color can be assigned to objects ([see Gitter](https://gitter.im/ruby2d/ruby2d?at=5bdcc6810445e15fad141515))
- [Sourav suggests](https://gitter.im/ruby2d/ruby2d?at=5ce0314f6366992a94de3c4e) looking for local Linux fonts here: `File.join(ENV['HOME'], %w(.local share fonts))`, ([more in Gitter](https://gitter.im/ruby2d/ruby2d?at=5ce79b2c0ac9852a952fa5b2))
- Enforce types on `set` e.g. using `.to_s`; for example, these should pass:
  ```
  set title: :something
  set title: %s(something)
  set title: 'something'.intern
  set title: 'something'.to_sym
  set title: Hash
  ```
- Pixel class (useful for visualizations)
- Fix for the RPI (probably a SDL2 GLES config bug, maybe we pre-compile and package with the gem)

# Ideas

- Bundle iOS/tvOS frameworks with gem? (See how big the `.gem` is)
- Arch installation for MRuby ([Gitter](https://gitter.im/ruby2d/ruby2d?at=5ce8e1bd83ae782aeec8ac07))
- Change resolutions after window show?
- Set default values for viewport l_width/_height, check if they get updated on resize
- Window events ([see Gitter](https://gitter.im/ruby2d/ruby2d?at=5cba3dab8446a6023e43412a), example:
  ```
  on :window_close do
    puts 'Shutting down!'
  end
  ```