# Motion and resource management

[中文](Motion-and-Performance-zh) · [Home](Home)

ArcadiaPlus combines Material 3 shapes, spring motion and route transitions inside the application. Flutter owns rendering and frame scheduling. The application does not integrate OPPO system Fluid Cloud or replace the operating system renderer.

## Shared motion policy

`AppMotion` defines durations, curves and springs. Navigation indicators and shape transitions retarget from their current position and velocity instead of resetting during rapid input. `AppMotionScope` propagates lifecycle and reduced-motion state to pages, dialogs and overlays. Backgrounding stops visual tickers while the network tunnel operates independently.

`FluidPage` reuses a parent or route timeline where available; the initial page receives one finite entrance. Nested sections do not stack full-page fades. List entrances and decorative shapes share the page timeline, with no periodic decorative refresh after settling. Material routes retain Android predictive back and iOS interactive back behavior.

Status, node selection, profile selection and empty states use a bounded catalogue of `material_new_shapes` morph pairs. Polygon matching is reused; animation updates clipping without rebuilding the child subtree. Press, selection, card and sheet transitions share the motion policy. Actions, forms and navigation retain separate layout responsibilities so motion does not compromise accessible hit targets.

## Profile sheets

All application bottom sheets use `showAppBottomSheet` above the root navigator. The profile form scrolls independently of its fixed save action, respecting system safe areas and keyboard insets. The auto-update switch uses a Material surface so ink feedback remains visible. Its interval field's size transition respects reduced motion.

## Memory bounds

Subscription downloads stream into a bounded buffer with a 16 MiB decoded-body limit and a 30-second total deadline. Both advertised lengths and chunked responses are checked; failures close the dedicated HTTP client. Profile size comes from file metadata instead of loading the entire configuration text.

Decoded image retention is capped at 16 MiB and 48 entries on mobile, or 32 MiB and 96 entries on desktop. Wallpaper decoding is bounded to 2048 pixels on both axes; blur filters the image itself behind a repaint boundary. Hidden DNS panels release Dart snapshots; logs and rules use bounded windows. These budgets exclude live images, GPU surfaces, native connection buffers, thread stacks and total process RSS.

## Performance acceptance

Compare the same device, configuration, build mode and traffic. Record PSS/RSS during idle, repeated navigation, profile editing, long-list scrolling, background recovery and after traffic stops. Use Flutter DevTools to record UI and raster frame timing, including tail latency at 60 Hz and higher refresh rates. Do not compare debug and release packages as evidence of a memory reduction.

Relevant regression suites include `profile_sheet_test.dart`, `expressive_shape_test.dart`, `fluid_page_test.dart`, `motion_scope_test.dart` and `app_memory_policy_test.dart`. They cover layout, interrupted motion, reduced motion, idle tickers and resource boundaries; they do not substitute for measured device frame rates or memory changes.
