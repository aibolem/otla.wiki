[Issues](https://github.com/aibolem/otla/wiki/Issues/)

[Issues from code google com](https://code.google.com/archive/p/otla/issues)



<div ng-hide="projectCtrl.project.notFound" class="maia-col-10">
        <hr>

        <!-- ngIf: projectCtrl.error -->

        <!-- Switch by project resource -->
        <!-- ngIf: !projectCtrl.error --><div ng-if="!projectCtrl.error" ng-switch="projectCtrl.resource" class="ng-scope">

          <!-- Project -->
          <!-- ngSwitchWhen: project -->

          <!-- Source -->
          <!-- ngSwitchWhen: source -->

          <!-- Issues -->
          <!-- ngSwitchWhen: issues --><div ng-switch-when="issues" class="ng-scope">
            <!-- ngIf: projectCtrl.issues == null -->

            <!-- ngIf: projectCtrl.issues.notFound -->

            <!-- ngIf: projectCtrl.issues.found --><div ng-if="projectCtrl.issues.found" class="ng-scope">
              <!-- ngIf: projectCtrl.issues.totalPages > 1 -->

              <table>
                <tbody>
                  <tr>
                    <th scope="col">ID</th>
                    <th scope="col">Status</th>
                    <th scope="col">Summary</th>
                  </tr>
                  <!-- ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/9" class="ng-binding">9</a>
                    </td>
                    <td><code class="ng-binding">New</code></td>
                    <td class="ng-binding">Otla with screens
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/8" class="ng-binding">8</a>
                    </td>
                    <td><code class="ng-binding">New</code></td>
                    <td class="ng-binding">Multiple screen loading scheme - need to move / rearange blocks
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/7" class="ng-binding">7</a>
                    </td>
                    <td><code class="ng-binding">New</code></td>
                    <td class="ng-binding">Edit block - seems to be not working
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/6" class="ng-binding">6</a>
                    </td>
                    <td><code class="ng-binding">New</code></td>
                    <td class="ng-binding">Otla - Windows 7 problem with mp3 coding
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/5" class="ng-binding">5</a>
                    </td>
                    <td><code class="ng-binding">New</code></td>
                    <td class="ng-binding">ZX Spectrum long programs cannot be converted to speedloading
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/4" class="ng-binding">4</a>
                    </td>
                    <td><code class="ng-binding">New</code></td>
                    <td class="ng-binding">MSX compatibility problem
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/3" class="ng-binding">3</a>
                    </td>
                    <td><code class="ng-binding">Fixed</code></td>
                    <td class="ng-binding">Error al reubicar la rutina de carga por debajo del bloque de bytes
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/2" class="ng-binding">2</a>
                    </td>
                    <td><code class="ng-binding">Fixed</code></td>
                    <td class="ng-binding">Reubicación por defecto para MSX
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Low</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">OpSys-All</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' --><tr ng-repeat="issue in projectCtrl.issues.issues | orderBy: '-id'" class="ng-scope">
                    <td>
                      <a href="/archive/p/otla/issues/1" class="ng-binding">1</a>
                    </td>
                    <td><code class="ng-binding">Fixed</code></td>
                    <td class="ng-binding">Borrar ficheros de la lista de otlaPlayer
                      <!-- ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Type-Defect</span>
                      </span><!-- end ngRepeat: label in issue.labels --><span ng-repeat="label in issue.labels" class="ng-scope">
                        <span class="gca-label ng-binding">Priority-Medium</span>
                      </span><!-- end ngRepeat: label in issue.labels -->
                    </td>
                  </tr><!-- end ngRepeat: issue in projectCtrl.issues.issues | orderBy: '-id' -->
                </tbody>
              </table>
            </div><!-- end ngIf: projectCtrl.issues.found -->
          </div><!-- end ngSwitchWhen: -->

          <!-- Wikis -->
          <!-- ngSwitchWhen: wikis -->

          <!-- Downloads -->
          <!-- ngSwitchWhen: downloads -->

          <!-- Default -->
          <!-- ngSwitchDefault: -->

        <!-- end Switch -->
        </div><!-- end ngIf: !projectCtrl.error -->
      </div>
