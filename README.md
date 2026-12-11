diff --git a/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/PythonPluginsEngine.kt b/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/PythonPluginsEngine.kt
index 38780bac..c8278e6c 100644
--- a/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/PythonPluginsEngine.kt
+++ b/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/PythonPluginsEngine.kt
@@ -196,6 +196,9 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
 
     var debuggerListener: PyObject? = null
 
+    // Set by loadPlugins() on the thread that loads the startup batch
+    private val batchLoading = ThreadLocal<Boolean>()
+
     @Volatile
     var basePluginClass: PyObject? = null
 
@@ -638,6 +641,8 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
                 return@runOnPluginsQueue
             }
 
+            resetImportCaches(getPluginsController().pluginsDir)
+            batchLoading.set(true)
             for (file in pluginFiles) {
                 val pluginId = file.name.substring(0, file.name.length - 3)
                 var validationResult: PluginsController.PluginValidationResult? = null
@@ -675,6 +680,7 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
                     getPluginsController().plugins[pluginId] = plugin
                 }
             }
+            batchLoading.remove()
 
             getPluginsController().notifyPluginsChanged()
             val enabledCount =
@@ -909,7 +915,9 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
 
         installPluginDependencies(pluginId, pluginMetadata, delegate)
 
-        refreshImportCaches(pluginId, File(filePath).parentFile)
+        // New dependencies need a fresh look at sys.path, plain batch loads do not
+        val resetCaches = batchLoading.get() != true || !pluginMetadata.getRequirements().isNullOrEmpty()
+        refreshImportCaches(pluginId, File(filePath).parentFile, resetCaches)
 
         PyObjectUtils.closeSafely(currentBasePluginClass["_begin_lifecycle"]?.call(pluginId))
         getPluginsController().watchdog.onPluginExecutionStarted(pluginId)
@@ -1005,7 +1013,7 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
         }
     }
 
-    private fun refreshImportCaches(pluginId: String, moduleDir: File?) {
+    private fun refreshImportCaches(pluginId: String, moduleDir: File?, resetCaches: Boolean = true) {
         val currentPython = python ?: return
         try {
             val sys = currentPython.getModule("sys")
@@ -1013,7 +1021,18 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
             if (sysModules != null) {
                 evictPluginModule(sysModules, pluginId, moduleDir)
             }
+        } catch (e: PyException) {
+            FileLog.e("Failed to refresh import caches for $pluginId", e)
+        }
+        if (resetCaches) {
+            resetImportCaches(moduleDir)
+        }
+    }
 
+    private fun resetImportCaches(moduleDir: File?) {
+        val currentPython = python ?: return
+        try {
+            val sys = currentPython.getModule("sys")
             val pathImporterCache = sys["path_importer_cache"]
             if (moduleDir != null && pathImporterCache != null) {
                 pathImporterCache.callAttr("pop", moduleDir.absolutePath, null)
@@ -1021,7 +1040,7 @@ class PythonPluginsEngine : PluginsController.PluginsEngine {
 
             currentPython.getModule("importlib").callAttr("invalidate_caches")
         } catch (e: PyException) {
-            FileLog.e("Failed to refresh import caches for $pluginId", e)
+            FileLog.e("Failed to reset import caches", e)
         }
     }
 
diff --git a/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/utils/PluginsWatchdog.kt b/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/utils/PluginsWatchdog.kt
index c39d4142..444ec2b7 100644
--- a/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/utils/PluginsWatchdog.kt
+++ b/TMessagesProj/src/full/java/com/exteragram/messenger/plugins/utils/PluginsWatchdog.kt
@@ -33,17 +33,21 @@ import java.io.File
 import java.util.concurrent.ConcurrentHashMap
 import java.util.concurrent.RejectedExecutionException
 import java.util.concurrent.ScheduledExecutorService
-import java.util.concurrent.ScheduledFuture
 import java.util.concurrent.ScheduledThreadPoolExecutor
 import java.util.concurrent.TimeUnit
+import java.util.concurrent.atomic.AtomicBoolean
 import kotlin.system.exitProcess
 
 class PluginsWatchdog(private val controller: PluginsController) {
-    private data class ExecutionInfo(val pluginId: String)
+    private class ExecutionInfo(val pluginId: String) {
+        val startedAt = System.nanoTime()
+    }
 
     private val executingPlugins = ConcurrentHashMap<Thread, ExecutionInfo>()
     private val frozenExecutions = ConcurrentHashMap<Thread, ExecutionInfo>()
-    private val scheduledChecks = ConcurrentHashMap<Thread, ScheduledFuture<*>>()
+    private val checkScheduled = AtomicBoolean()
+
+    @Volatile
     private var scheduler: ScheduledExecutorService? = null
 
     fun start() {
@@ -52,18 +56,14 @@ class PluginsWatchdog(private val controller: PluginsController) {
             return
         }
 
-        scheduler = ScheduledThreadPoolExecutor(1).apply {
-            removeOnCancelPolicy = true
-        }
+        checkScheduled.set(false)
+        scheduler = ScheduledThreadPoolExecutor(1)
     }
 
     fun stop() {
-        for (check in scheduledChecks.values) {
-            check.cancel(false)
-        }
-        scheduledChecks.clear()
         scheduler?.shutdownNow()
         scheduler = null
+        checkScheduled.set(false)
         for (info in frozenExecutions.values) {
             controller.plugins[info.pluginId]?.setNotResponding(false)
         }
@@ -88,42 +88,13 @@ class PluginsWatchdog(private val controller: PluginsController) {
                     .postNotificationNameOnUIThread(NotificationCenter.pluginIsNotResponding)
             }
         }
-        scheduledChecks.remove(thread)?.cancel(false)
-        val currentScheduler = scheduler ?: return
-        try {
-            scheduledChecks[thread] = currentScheduler.schedule({
-                try {
-                    var stateChanged = false
-                    executingPlugins.computeIfPresent(thread) { _, currentInfo ->
-                        if (currentInfo === info) {
-                            frozenExecutions[thread] = info
-                            val plugin = controller.plugins[pluginId]
-                            if (plugin != null && !plugin.isNotResponding()) {
-                                plugin.setNotResponding(true)
-                                stateChanged = true
-                            }
-                        }
-                        currentInfo
-                    }
-                    if (stateChanged) {
-                        NotificationCenter.getGlobalInstance()
-                            .postNotificationNameOnUIThread(NotificationCenter.pluginIsNotResponding)
-                    }
-                } catch (e: Exception) {
-                    FileLog.e(e)
-                }
-            }, 5, TimeUnit.SECONDS)
-        } catch (_: RejectedExecutionException) {
-            executingPlugins.remove(thread, info)
-        }
+        scheduleCheck(TIMEOUT_NANOS)
     }
 
     fun onPluginExecutionFinished(pluginId: String) {
         val thread = Thread.currentThread()
         val info = executingPlugins[thread]
         if (info != null && info.pluginId == pluginId && executingPlugins.remove(thread, info)) {
-            scheduledChecks.remove(thread)?.cancel(false)
-
             val frozenExecution = frozenExecutions.remove(thread)
             if (frozenExecution != null && frozenExecutions.values.none { it.pluginId == frozenExecution.pluginId }) {
                 controller.plugins[frozenExecution.pluginId]?.setNotResponding(false)
@@ -133,6 +104,57 @@ class PluginsWatchdog(private val controller: PluginsController) {
         }
     }
 
+    // At most one check is pending. It is never later than the earliest deadline,
+    // because every new execution expires after the ones already waiting.
+    private fun scheduleCheck(delayNanos: Long) {
+        val currentScheduler = scheduler ?: return
+        if (checkScheduled.get() || !checkScheduled.compareAndSet(false, true)) {
+            return
+        }
+        try {
+            currentScheduler.schedule(::checkExecutions, delayNanos, TimeUnit.NANOSECONDS)
+        } catch (_: RejectedExecutionException) {
+            checkScheduled.set(false)
+        }
+    }
+
+    private fun checkExecutions() {
+        // Reset before reading the map, so an execution added meanwhile schedules its own check
+        checkScheduled.set(false)
+        try {
+            val now = System.nanoTime()
+            var nextDelay = Long.MAX_VALUE
+            var stateChanged = false
+            for ((thread, info) in executingPlugins) {
+                val remaining = TIMEOUT_NANOS - (now - info.startedAt)
+                if (remaining > 0) {
+                    nextDelay = minOf(nextDelay, remaining)
+                    continue
+                }
+                executingPlugins.computeIfPresent(thread) { _, currentInfo ->
+                    if (currentInfo === info) {
+                        frozenExecutions[thread] = info
+                        val plugin = controller.plugins[info.pluginId]
+                        if (plugin != null && !plugin.isNotResponding()) {
+                            plugin.setNotResponding(true)
+                            stateChanged = true
+                        }
+                    }
+                    currentInfo
+                }
+            }
+            if (stateChanged) {
+                NotificationCenter.getGlobalInstance()
+                    .postNotificationNameOnUIThread(NotificationCenter.pluginIsNotResponding)
+            }
+            if (nextDelay != Long.MAX_VALUE) {
+                scheduleCheck(nextDelay)
+            }
+        } catch (e: Exception) {
+            FileLog.e(e)
+        }
+    }
+
     fun forceDisablePlugin(pluginId: String, activity: Activity?) {
         disablePluginPref(pluginId)
         restartApp(activity)
@@ -175,6 +197,8 @@ class PluginsWatchdog(private val controller: PluginsController) {
     }
 
     companion object {
+        private val TIMEOUT_NANOS = TimeUnit.SECONDS.toNanos(5)
+
         @JvmStatic
         fun showNotRespondingAlert(plugin: Plugin) {
             val fragment = LaunchActivity.getSafeLastFragment() ?: return
diff --git a/plugins-pysdk/src/_sdk_version.py b/plugins-pysdk/src/_sdk_version.py
index 3ee35a3c..1b60177e 100644
--- a/plugins-pysdk/src/_sdk_version.py
+++ b/plugins-pysdk/src/_sdk_version.py
@@ -8,8 +8,8 @@
 # Licensed under the GNU GPL v. 3 or later, with the additional terms
 # in ADDITIONAL_TERMS.md at the root of the repository.
 
-__version__ = "1.4.6.5"
-version = (1, 4, 6, 5)
+__version__ = "1.4.6.6"
+version = (1, 4, 6, 6)
 version_str = __version__
 
 __beta__ = False
@@ -56,6 +56,9 @@ class SafeModeImporter(importlib.abc.MetaPathFinder, importlib.abc.Loader):
     
     @classmethod
     def c(cls): # check state
+        if cls.I and not cls.E:
+            return
+
         caller_is_plugin = False
         try:
             frame = sys._getframe(1)
diff --git a/plugins-pysdk/src/extera_utils/metadata_parser.py b/plugins-pysdk/src/extera_utils/metadata_parser.py
index 3094eca8..f8cf11b0 100644
--- a/plugins-pysdk/src/extera_utils/metadata_parser.py
+++ b/plugins-pysdk/src/extera_utils/metadata_parser.py
@@ -8,9 +8,13 @@
 # Licensed under the GNU GPL v. 3 or later, with the additional terms
 # in ADDITIONAL_TERMS.md at the root of the repository.
 
+import _sdk_version
 import ast
+import hashlib
 import io
+import json
 import os
+import threading
 import tokenize
 import traceback
 
@@ -26,6 +30,49 @@ ALLOWED_KEYS = {
     "__category__"
 }
 
+# Tokenizing runs in pure Python and covers the whole file, so results for installed
+# plugins are kept between app starts and reused while the content stays the same.
+CACHE_FILE_NAME = ".metadata_cache.json"
+_caches = {}
+_cache_lock = threading.Lock()
+
+
+def _sdk_stamp():
+    # a newer SDK may parse differently
+    return getattr(_sdk_version, "__version__", "")
+
+
+def _load_cache(plugins_dir):
+    cache = _caches.get(plugins_dir)
+    if cache is None:
+        try:
+            with open(os.path.join(plugins_dir, CACHE_FILE_NAME), 'r', encoding='utf-8') as f:
+                cache = json.load(f)
+        except (OSError, ValueError, RecursionError):
+            cache = None
+        if not isinstance(cache, dict) or cache.get("sdk") != _sdk_stamp():
+            cache = {"sdk": _sdk_stamp(), "files": {}}
+        _caches[plugins_dir] = cache
+    return cache["files"]
+
+
+def _store(plugins_dir, file_name, digest, metadata):
+    if not all(isinstance(v, (str, int, float, type(None))) for v in metadata.values()):
+        return
+    with _cache_lock:
+        files = _load_cache(plugins_dir)
+        files[file_name] = [digest, dict(metadata)]
+        for name in list(files):
+            if not os.path.exists(os.path.join(plugins_dir, name)):
+                del files[name]
+        path = os.path.join(plugins_dir, CACHE_FILE_NAME)
+        try:
+            with open(path + ".tmp", 'w', encoding='utf-8') as f:
+                f.write(json.dumps(_caches[plugins_dir]))
+            os.replace(path + ".tmp", path)
+        except (OSError, ValueError):
+            pass
+
 
 def _metadata_statements(source):
     lines = source.splitlines(keepends=True)
@@ -68,6 +115,15 @@ def get_metadata(file_path):
         with open(file_path, 'r', encoding='utf-8') as f:
             source = f.read()
 
+        plugins_dir, file_name = os.path.split(os.path.abspath(file_path))
+        digest = None
+        if os.path.basename(plugins_dir) == "plugins":
+            digest = hashlib.sha256(source.encode("utf-8")).hexdigest()
+            with _cache_lock:
+                entry = _load_cache(plugins_dir).get(file_name)
+            if isinstance(entry, list) and len(entry) == 2 and entry[0] == digest:
+                return dict(entry[1])
+
         for statement in _metadata_statements(source):
             try:
                 tree = ast.parse(statement, filename=file_path)
@@ -94,4 +150,7 @@ def get_metadata(file_path):
     if "min_version" in metadata:
         metadata.setdefault("app_version", ">=" + str(metadata.pop("min_version")))
 
+    if digest is not None:
+        _store(plugins_dir, file_name, digest, metadata)
+
     return metadata
diff --git a/plugins-pysdk/src/plugin_settings.py b/plugins-pysdk/src/plugin_settings.py
index 8d488c99..7f57a942 100644
--- a/plugins-pysdk/src/plugin_settings.py
+++ b/plugins-pysdk/src/plugin_settings.py
@@ -91,7 +91,8 @@ def _save_settings_to_file() -> bool:
                 delete=False,
             ) as f:
                 temp_path = f.name
-                json.dump(_settings_cache, f, indent=2)
+                # dumps() without indent uses the C encoder, dump() never does
+                f.write(json.dumps(_settings_cache, separators=(",", ":")))
                 f.flush()
                 os.fsync(f.fileno())
 
@@ -131,6 +132,10 @@ def set_setting(plugin_id: str, key: str, value: Any):
     _sdk_version.Z.c()
     with _lock:
         previous_settings = _settings_cache.get(plugin_id, _MISSING)
+        if previous_settings is not _MISSING and type(value) in (bool, int, str, type(None)):
+            current = previous_settings.get(key, _MISSING)
+            if type(current) is type(value) and current == value:
+                return
         updated_settings = (
             {} if previous_settings is _MISSING else dict(previous_settings)
         )
diff --git a/plugins-pysdk/tests/test_metadata_parser.py b/plugins-pysdk/tests/test_metadata_parser.py
index 64cb5f70..5a9cc7ab 100644
--- a/plugins-pysdk/tests/test_metadata_parser.py
+++ b/plugins-pysdk/tests/test_metadata_parser.py
@@ -95,6 +95,30 @@ class MetadataParserTest(unittest.TestCase):
         with self.assertRaisesRegex(Exception, "Failed to parse metadata"):
             self.parse('__id__ = "probe"\nx = """unterminated\n')
 
+    def test_installed_plugin_is_tokenized_once_until_it_changes(self):
+        with tempfile.TemporaryDirectory() as root:
+            plugins = os.path.join(root, "plugins")
+            os.mkdir(plugins)
+            path = os.path.join(plugins, "probe.py")
+
+            def write(name):
+                with open(path, "w", encoding="utf-8") as output:
+                    output.write(f'__id__ = "probe"\n__name__ = "{name}"\n')
+
+            write("First")
+            with mock.patch.object(
+                metadata_parser, "_metadata_statements",
+                wraps=metadata_parser._metadata_statements,
+            ) as tokenized:
+                self.assertEqual(metadata_parser.get_metadata(path)["name"], "First")
+                metadata_parser._caches.clear()  # as after an app restart
+                self.assertEqual(metadata_parser.get_metadata(path)["name"], "First")
+                self.assertEqual(tokenized.call_count, 1)
+
+                write("Other")
+                self.assertEqual(metadata_parser.get_metadata(path)["name"], "Other")
+                self.assertEqual(tokenized.call_count, 2)
+
 
 if __name__ == "__main__":
     unittest.main()