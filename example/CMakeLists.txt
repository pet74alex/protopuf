#   Created in 2026 by pet74alex using AI tools (no copyright claimed on AI-generated code)
#
#   Licensed under the Apache License, Version 2.0 (the "License");
#   you may not use this file except in compliance with the License.
#   You may obtain a copy of the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
#   Unless required by applicable law or agreed to in writing, software
#   distributed under the License is distributed on an "AS IS" BASIS,
#   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
#   See the License for the specific language governing permissions and
#   limitations under the License.

add_executable(otel_example
    otel/main.cpp)

target_link_libraries(otel_example PRIVATE protopuf)

add_test(NAME run_otel_example COMMAND otel_example)
